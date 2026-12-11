---
title: "Automating DNS Delegation Management via DDNS"
abbrev: DDNS Updates of Delegation Information
docname: draft-ietf-dnsop-delegation-mgmt-via-ddns-03
date: {DATE}
category: std
submissiontype: IETF

ipr: trust200902
area: Internet
workgroup: DNSOP Working Group
keyword: Internet-Draft

stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:
 -
    ins: J. Stenstam
    name: Johan Stenstam
    organization: The Swedish Internet Foundation
    country: Sweden
    email: johan.stenstam@internetstiftelsen.se
 -
    ins: E. Bergström
    name: Erik Bergström
    organization: The Swedish Internet Foundation
    country: Sweden
    email: erik.bergstrom@internetstiftelsen.se
 -
    ins: L. Fernandez
    name: Leon Fernandez
    organization: The Swedish Internet Foundation
    country: Sweden
    email: leon.fernandez@internetstiftelsen.se
 -
    ins: P. Thomassen
    name: Peter Thomassen
    organization: deSEC
    country: Germany
    email: peter@desec.io

normative:

informative:
  DNSKEY-IANA:
    title: "DNS Security Algorithm Numbers"
    target: "https://www.iana.org/assignments/dns-sec-alg-numbers"
    author:
      - org: "IANA"

--- abstract

Delegation information (i.e., the NS RRset, possible glue, possible DS
records) should always be kept consistent between child zone and parent
zone. However, in practice that is not always the case.

This document specifies a mechanism for automating the necessary
updates, based on DNS Dynamic Updates (DDNS) secured with SIG(0)
signatures, sent from the child to the parent. The target of the
update is discovered via the DSYNC record defined in RFC 9859. The
mechanism does not require the child zone to be DNSSEC-signed.

TO BE REMOVED: This document is being collaborated on in Github at:
[https://github.com/johanix/draft-ietf-dnsop-delegation-mgmt-via-ddns](https://github.com/johanix/draft-ietf-dnsop-delegation-mgmt-via-ddns).
The most recent working version of the document, open issues, etc,
should all be available there.  The authors (gratefully) accept pull
requests.

--- middle

# Introduction

Maintenance of a DNS delegation requires occasional changes to the
delegation information held by the parent (NS RRset, glue, DS RRset).
When the delegation information is out of date the child zone is
usually working fine, but without the amount of redundancy that the
zone owner likely expects to have.

Existing automation has the parent retrieve the desired state from the
child zone, using CDS/CDNSKEY records for DS updates {{!RFC7344}}
{{!RFC8078}} {{!RFC9615}} and CSYNC records for NS and glue updates
{{!RFC7477}} (see also {{!RFC9975}} and {{!RFC10026}}). Generalized
notifications {{!RFC9859}} allow the child to trigger such
CDS/CDNSKEY/CSYNC processing on demand. These methods are only
applicable to DNSSEC-signed child zones.

This document specifies an alternative mechanism to automate the
updating of delegation information in the parent zone for a child
zone based on DNS Dynamic Updates {{!RFC2136}} secured with SIG(0)
signatures {{!RFC2931}} {{!RFC3007}}. Unlike a NOTIFY, which is only a
hint that prompts the recipient to make its own lookups, the DNS
UPDATE in this case is essentially a message that says:

    "the delegation information for this child zone has changed; here
    is the exact change; here is the proof that the change is
    authentic"

The mechanism is thus not dependent on the child (and parent) being
DNSSEC-signed.

Updating delegation information in the parent via DNS UPDATE is not a
new idea; there is prior art, including the expired
{{?I-D.andrews-dnsop-update-parent-zones}}. Using DNS UPDATE across
organizational boundaries, however, poses two problems: the sender
needs to know where to send the update, and the recipient will
typically not want a primary nameserver to apply it to the running
zone automatically.

This document addresses both. It does not define a new message format:
the child's request is an ordinary SIG(0)-signed DNS UPDATE
message. What this document adds is

* a way for the parent to announce, via the DSYNC mechanism
  {{!RFC9859}}, whether it accepts such updates for a given child and
  where they are to be sent ({{locating}});

* rules for how the recipient handles them ({{processing}}): unlike a
  primary server implementing {{!RFC2136}}, it does not apply the
  update to the zone directly, but subjects the requested change to
  policy and acceptance checks and may then pass it on to a
  provisioning system;

* the SIG(0) key management needed to authenticate the updates
  ({{keys}}).

Readers are expected to be familiar with DNS UPDATE, SIG(0), and
DNSSEC {{!RFC9364}}, as well as with generalized notifications, in
particular with the DSYNC record type and its use for locating a
parent-side service (Sections 2, 3, and 4.1 of {{!RFC9859}}).
DNS-specific terminology can be found in {{!RFC9499}}.

## Requirements Notation

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 {{!RFC2119}} {{!RFC8174}} when, and only when, they appear in
all capitals, as shown here.

## Terminology

Child, Parent
: See Section 7 of {{!RFC9499}}. Where the child takes an active role
  (such as sending an UPDATE or holding a private key), the term refers
  to the entity acting for the child zone, typically the child DNS
  operator.

Delegation information
: The NS RRset of a delegation as published in the parent zone, any
  associated glue records, and the DS RRset (if any).

DNS UPDATE
: In this document, the term implies secure dynamic update
  {{!RFC3007}} authenticated with SIG(0).

SIG(0)
: The DNS transaction authentication mechanism of {{!RFC2931}}, which
  is based on public-key signatures. SIG(0) public keys are published
  in KEY records, not DNSKEY records: when DNSSEC moved its zone keys
  to the DNSKEY record, the KEY record was kept for SIG(0) and TKEY
  use only (Section 3 of {{?RFC3755}}).

UPDATE Receiver
: The logical role that receives and processes DNS UPDATE messages on
  behalf of, or under the authority of, the parent zone operator. This
  role may be co-located with the parent's primary name server, run as
  a separate dedicated service operated by the parent, or operated by a
  third party (such as a registrar) on the parent's behalf.

Bootstrap
: The process by which the UPDATE Receiver learns a child's SIG(0)
  public key and establishes trust in it.  A key that has been
  received but not yet validated is "known"; once validated it is
  promoted to "trusted".

The terms "signaling domain", "signaling name", and "signaling type"
are used as defined in Section 1.1 of {{!RFC9615}}.

# Locating the Target for a DNS UPDATE {#locating}

The DSYNC record type (Section 2 of {{!RFC9859}}) allows a parent to
publish where messages for delegation maintenance are to be sent:

    {qname}   IN  DSYNC  {RRtype} {scheme} {port} {target}

This document defines a new {scheme} for the same record that is used
for generalized NOTIFY. Scheme=TBD is here defined as "UPDATE", as in
"send a DNS UPDATE to {target} on port {port}".  By publishing a DSYNC
record with this scheme and with {RRtype} set to ANY (the scheme is
not specific to a record type), a parent announces that DNS UPDATEs
for delegation maintenance are accepted by the UPDATE Receiver at that
location. This adds type code 255 to the {RRtype} values supported in
DSYNC records (Section 2.1 of {{!RFC9859}}), with "ANY" as its
presentation format.

Apart from the new scheme, the UPDATE mechanism uses exactly the same
method of publishing and locating the target as is used for
generalized NOTIFY: the parent publishes the DSYNC record as described
in Section 3 of {{!RFC9859}}, and the sender determines the name to
look up (such as `child._dsync.example.` for the child zone
`child.example.`) and retrieves the DSYNC RRset by following the steps
of Section 4.1 of {{!RFC9859}}.

Example 1: a parent zone announces support for DNS UPDATE as a
mechanism for delegation synchronization for all child zones:

    *._dsync.example.  IN DSYNC ANY UPDATE 5302 ddns-receiver.example.

Example 2: a parent zone announces support for different DNS UPDATE
targets on a per-child basis:

    childA._dsync.example.  IN DSYNC ANY UPDATE 5302 rr1.example.net.
    childB._dsync.example.  IN DSYNC ANY UPDATE 5302 rr3.example.net.
    childC._dsync.example.  IN DSYNC ANY UPDATE 5302 rr2.example.net.

# Updating Delegation Information via DNS UPDATE

## Scope

This document only addresses the specific case of a child zone that
makes a change in its DNS delegation information that will require an
update of the corresponding information in the parent zone. The
following changes are in scope:

* changes to the NS RRset
* changes to glue (if any)
* changes to the DS RRset (if any)
* changes to the child's KEY RRset as held by the UPDATE Receiver
  (only used for validation of UPDATE messages, see {{keys}})

Whether other updates are accepted is a matter of UPDATE Receiver
policy and outside the scope of this document. Later documents may
extend the scope, for example to new types of delegation records.

## Sending the UPDATE {#sending}

The DSYNC RRset is looked up, typically by the child primary name
server or by a separate agent for the child, at the time that the
delegation information for the child zone changes in some way that
requires an update in the parent zone. If it contains a record with
{RRtype} ANY and the "UPDATE" scheme, the child sends a DNS UPDATE
with the exact change to the indicated target, signed with its SIG(0)
key; otherwise, this mechanism is not available for the child. The
Zone Section of the UPDATE (Section 2.3 of {{!RFC2136}}) names the
parent zone, as determined during the DSYNC lookup. An UPDATE message
MUST NOT contain both changes to the delegation information and
changes to the KEY RRset. The validity period of its signature SHOULD
NOT extend more than 5 minutes into the past or the future (Section
3.3 of {{!RFC2931}}), and each new UPDATE SHOULD have a later
signature inception time than the previous one (see {{replay}}).

DNS UPDATEs MUST NOT be carried over unencrypted UDP. They are carried
over TCP or over an encrypted transport such as DNS over TLS (DoT)
{{?RFC7858}}, DNS over QUIC (DoQ) {{?RFC9250}}, or DNS over HTTPS
(DoH) {{?RFC8484}}; this avoids the spoofing and fragmentation
exposure of plain UDP and accommodates large SIG(0) signatures.
UPDATE Receivers MUST support SIG(0)-signed UPDATEs over TCP (which
Section 3.1 of {{!RFC2931}} leaves optional). A child can learn which
encrypted transports an UPDATE Receiver supports from its SVCB record
({{publishing}}).

An UPDATE MUST include an OPT record {{!RFC6891}}: some of the
response codes used by this mechanism ({{responses}}), like Extended
DNS Errors {{!RFC8914}}, can only be conveyed in an OPT record, which
a response cannot carry unless the request did (Section 7 of
{{!RFC6891}}).

The OPT record MAY carry an EDNS0 Report-Channel option {{!RFC9567}}
naming the child's agent domain, as Section 4 of {{!RFC9859}}
describes for NOTIFY messages. As specified in Section 4.2.1 of
{{!RFC9859}}, the agent domain MUST be subordinate or equal to one
of the NS hostnames of the child's delegation in the parent zone;
otherwise, the UPDATE Receiver ignores the option.

In a report query (Section 6.1.1 of {{!RFC9567}}), the subject query
name is the child zone, the QTYPE label holds the type of each RRset
whose change failed, and the extended DNS error code is 0 (Other
Error) {{!RFC8914}} unless a more specific one applies. Example for a
failed DS change: `_er.43.child.example.<EDE>._er.<agent domain>`.

## Processing the UPDATE in the UPDATE Receiver {#processing}

The UPDATE Receiver performs the checks below. The first check that
fails determines the response; the UPDATE is then not applied.

1. Format: The UPDATE includes an OPT record and does not contain both
   changes to delegation information and changes to the KEY RRset.
   Otherwise, the response is FORMERR.

2. Key: The key that signed the UPDATE is known to the UPDATE Receiver
   (otherwise: BADKEY). For a bootstrap UPDATE ({{bootstrap}}), the key
   is taken from the UPDATE itself.

3. Signature: The signature's inception and expiration times are
   acceptable as specified in {{replay}} (otherwise: BADTIME), and the
   signature verifies (otherwise: REFUSED).

4. Trust: The key is trusted (otherwise: REFUSED with one of the
   Extended DNS Errors listed in {{responses}}). A bootstrap UPDATE
   whose key is not yet trusted is exempt from this check; it is
   processed as described in {{bootstrap}} instead of checks 5 to 7.

5. Authorization: The UPDATE Receiver MUST only allow updates to the
   delegation information or the KEY RRset of a child zone when the
   UPDATE is signed by
   a trusted SIG(0) key whose name is the exact same name as the child
   zone, unless it implements an alternative authorization scheme that
   provides per-child authorization of equivalent strength (for
   example a registrar-operated key authorized for each of the
   children managed by that registrar). Otherwise, the response is
   REFUSED.

6. Update policy: The UPDATE only contains changes permitted by the
   UPDATE Receiver's policy, which typically allows only changes to
   the NS RRset, glue and DS RRset. Changes to the child's KEY RRset
   are accepted only as described in {{keys}}. In any case, changes to
   records whose owner name is neither the name of the child zone nor
   subordinate to it MUST NOT be accepted. Otherwise, the response
   is REFUSED.

7. Acceptance checks: The requested change passes the same acceptance
   checks that apply when a change is requested via CDS/CDNSKEY or
   CSYNC records, except for requirements on the consistency of such
   records across nameservers {{!RFC9975}} (the change is fully
   specified by the UPDATE itself). In particular, an updated DS RRset
   MUST NOT break the delegation (Section 4.1 of {{!RFC7344}}), i.e.,
   it has to allow continued DNSSEC validation if deployed
   (Recommendation 1b in Section 4.1 of {{!RFC10026}}). Deleting the
   entire DS RRset does not break the delegation (compare Section 4 of
   {{!RFC8078}}). For NS and glue changes, the restrictions of
   Sections 3.2.1 and 3.2.2 of {{!RFC7477}} apply to the resulting
   delegation. In addition, the UPDATE Receiver SHOULD check that the
   update, if applied, does not break the delegation (Section 3.2 of
   {{!RFC9975}}). Otherwise, the response is REFUSED.

If these requirements are fulfilled the change may be applied to the
parent zone in whatever manner the parent zone is maintained, and the
response is NOERROR. The parent MAY choose the TTLs of the resulting
records independently of those in the UPDATE. A null UPDATE
({{rollover}}) passes checks 5 to 7 and changes nothing, not even the
SOA serial of the parent zone. The UPDATE Receiver answers it itself
and does not pass it on.

## Interpretation of the Response {#responses}

The interpretation of the different responses to DNS UPDATE is
documented in Section 2.2 of {{!RFC2136}}.  The following cases are of
particular relevance:

NOERROR
: The DNS UPDATE has been received and
  accepted, i.e., the change to the parent DNS data should be expected
  to be published in the parent zone at some future time. This is not
  a guarantee: where the UPDATE Receiver passes the change on (e.g.,
  to a registry), it may still be rejected there. If so, and the
  UPDATE carried a Report-Channel option ({{sending}}), the UPDATE
  Receiver SHOULD report the failure to that agent domain
  (Recommendation 3 in Section 5.1 of {{!RFC10026}}).

FORMERR
: The UPDATE does not meet the requirements of {{sending}}.

REFUSED
: The UPDATE Receiver declines to process the UPDATE, for example
  because the signature does not verify, or because the requested
  change is not permitted or fails an acceptance check. REFUSED may
  also be a transient condition (for example a rate-limit rejection,
  see {{dos}}); a child SHOULD NOT treat a single REFUSED as a
  permanent signal to stop, but MAY do so after repeated REFUSED
  responses over time.

BADKEY
: The UPDATE Receiver does not have access to the public SIG(0) key
  needed for signature verification, i.e., the key is unknown to
  it. In this case the child should fall back to bootstrap of the
  SIG(0) public key ({{bootstrap}}).

BADTIME
: The inception and expiration times of the SIG(0) signature are not
  acceptable to the UPDATE Receiver ({{replay}}), most likely due to
  clock skew. The child should check its clock before sending a newly
  signed UPDATE.

BADKEY (17) and BADTIME (18) were defined for TSIG {{!RFC8945}}, which
conveys them in an error field of its own. SIG(0) has no such field,
so they are returned as extended RCODEs in the OPT record of the
response. BADSIG is not used because its value (16) designates BADVERS
in that context {{!RFC6891}}.

When the child's key is known to the UPDATE Receiver but not trusted,
the REFUSED response carries one of the following Extended DNS Error
codes {{!RFC8914}} (see {{iana}}):

* "SIG(0) key known but not yet trusted": indicating that
  bootstrap of the key is not yet complete. Waiting may resolve the
  issue.

* "SIG(0) key known but validation failed": indicating that
  bootstrap has failed and waiting will not resolve the issue. After
  correcting the cause, the child can send a new bootstrap UPDATE.

* "Automatic SIG(0) bootstrap not supported; manual bootstrap
  required": indicating that the UPDATE Receiver only supports manual
  bootstrap ({{manual}}).

Extended DNS Errors, including others that an UPDATE Receiver may add,
are diagnostic information and MUST NOT alter protocol processing
(Section 6 of {{!RFC8914}}): the child's handling of the response is
governed by the RCODE. A child can inquire about the state of its
key with a null UPDATE ({{rollover}}).

If no response is received, it is not possible to know whether the DNS
UPDATE has been processed.  A sender that retries SHOULD wait at least
5 seconds before treating the absence of a response as a timeout,
SHOULD apply exponential backoff between successive retries
(e.g. doubling the interval each time), and SHOULD give up after no
more than 5 retries for a given UPDATE.

# Management of SIG(0) Public Keys {#keys}

Only the child should have access to the SIG(0) private key. The
corresponding SIG(0) public key only needs to be available to the
parent UPDATE Receiver (e.g., in some sort of database). Where this
document refers to (changes to) the child's KEY RRset in the context
of UPDATE messages, it means this state held by the UPDATE Receiver;
it is not published in the parent zone.

## Bootstrapping the Child's Key {#bootstrap}

Bootstrap of the child public SIG(0) key to be trusted by the UPDATE
Receiver may be done either manually or automatically, subject to the
UPDATE Receiver policy. In both cases, it is initiated by the child
issuing a self-signed DNS UPDATE (the "bootstrap UPDATE") to the
UPDATE Receiver containing:

    DEL child.example. 0     ANY KEY
    ADD child.example. {ttl} IN  KEY ...

The first record is an instruction to delete any previous keys for
this child (Section 2.5.2 of {{!RFC2136}}). The second is an
instruction to add the new key.

A self-signature is made by the very key being added, so its
validation proves only that the sender possesses the corresponding
private key, not that the sender is authorized to manage the child's
delegation. When receiving such a message (where the self-signature
validates) the UPDATE Receiver therefore SHOULD mark that key as
"known" (but not yet trusted) and put it into a queue for validation
by one of the methods below, depending on its policy and on the DNSSEC
status of the child zone and its nameservers. The response to the
bootstrap UPDATE is then NOERROR, which does not indicate that the key
is trusted; if the key is not queued (e.g., because the name is not
delegated), the response is REFUSED. For the automatic methods, the
key needs to be published in the DNS before the bootstrap UPDATE is
sent.  Below, a KEY RRset is said to contain the key if one of its
records has the same RDATA as the KEY record in the bootstrap UPDATE.

The failure of a DNSSEC-based method cannot be remedied by a weaker
one. The method of {{unsigned}} MUST NOT be used unless no DS RRset
is published for the child and a lookup of the KEY RRset at each of
the child's signaling names ({{via-ns}}) yields a secure denial of
existence or an insecure response (any other outcome, including a
lookup failure, rules the method out). Furthermore, a key validated
with that method MUST NOT supersede a trusted key that was validated
with another method.

The UPDATE Receiver selects the method: the bootstrap UPDATE does not
name one, and the UPDATE Receiver performs the validation. The
applicable method follows from the DNSSEC status of the child. If a DS
RRset is published for the child, it is the method of
{{at-apex}}. Otherwise, it is the method of {{via-ns}} if signaling
records exist, and else the method of {{unsigned}}, subject to the
restriction above and to the UPDATE Receiver's policy. Manual
bootstrap ({{manual}}) is possible in all cases. The child publishes
its key wherever it can, guided by the SVCB record ({{publishing}}).

In case of validation success the key SHOULD be promoted to "trusted"
by the UPDATE Receiver. At this point the `DEL` instruction takes
effect, i.e., any previous keys are deleted. In case of validation
failure the key MUST NOT, without additional validation, be
promoted. If the bootstrap UPDATE carried a Report-Channel option
({{sending}}), the UPDATE Receiver SHOULD report the failure to that
agent domain. The UPDATE Receiver MUST NOT delete any old keys until the
new key has been validated and therefore promoted to "trusted". This
prevents an adversary from causing a parent to invalidate the child
key by just sending a self-signed bootstrap UPDATE.

### When Child Zone Is DNSSEC-signed {#at-apex}

If the child zone is DNSSEC-signed (including a signed delegation via
a DS record), then the KEY record containing the SIG(0) public key
located at the zone apex can be looked up and validated by the
UPDATE Receiver.

    child.example. IN KEY ...
    child.example. IN RRSIG KEY ...

To validate the key, the UPDATE Receiver MUST retrieve the KEY RRset
at the child apex, with DNSSEC validation, from all IP addresses of
each nameserver listed in the delegation, as Section 3 of
{{!RFC9975}} describes for CDS/CDNSKEY. Validation succeeds if every
response is DNSSEC-secure, the KEY RRsets are identical, and they
contain the key received in the bootstrap UPDATE. A secure KEY RRset
from a single nameserver is not sufficient: in a multi-provider
setup, one provider could otherwise publish a key of its own and take
over the delegation. A nameserver that does not respond SHOULD be
retried later. Unlike in Section 3 of {{!RFC9975}}, it is not removed
from consideration: if responses from all addresses have not been
obtained by the time the UPDATE Receiver stops retrying, validation
fails.

### When Child Nameservers Are In DNSSEC-signed Zones {#via-ns}

If the child zone is not securely delegated but has authoritative
nameservers located in DNSSEC-signed zones, the key can be
authenticated using the signaling mechanism of {{!RFC9615}}, with KEY
records in place of CDS/CDNSKEY records and with the signaling type
`_sig0key` in place of `_dsboot`. To this end, the KEY RRset published
at the child apex is co-published at the signaling name under each
signaling domain (Section 4.1 of {{!RFC9615}}), i.e., at the name
`_sig0key.{child}._signal.{nameserver}` for each nameserver hostname
outside the child domain. As in {{!RFC9615}}, the copy at the child
apex is part of this method; this is unrelated to the method of
{{at-apex}}, which only applies to securely delegated child zones.

Example: assume that the unsigned child zone `child.example.` has
the nameservers `ns1.example.net`, `ns2.example.org`, and
`ns3.child.example`. The KEY RRset is then co-published, with DNSSEC
signatures, at:

    _sig0key.child.example._signal.ns1.example.net. IN KEY ...
    _sig0key.child.example._signal.ns2.example.org. IN KEY ...

(No signaling records are needed for the in-domain
`ns3.child.example`.)

To validate the key, the UPDATE Receiver MUST execute the steps of
Section 4.2 of {{!RFC9615}}, retrieving the KEY RRset instead of the
CDS/CDNSKEY RRsets. That is, the KEY RRset retrieved from the child
apex via each of the delegation's nameservers has to equal the copies
retrieved, with DNSSEC validation, from each signaling name; a signed
KEY RRset under a single nameserver's hostname is not
sufficient. Validation succeeds if the procedure completes without
error and the KEY RRset contains the key received in the bootstrap
UPDATE.

Signaling records are published by the operators of the respective
nameservers; how the key is conveyed to them in a multi-provider setup
is out of scope for this document.

### When Child Zone Is Unsigned {#unsigned}

If neither of the above methods is applicable (see also the
restriction in {{bootstrap}}), it is possible for the UPDATE Receiver
to use a "bootstrap policy" modeled after the "Accept after Delay"
method of Section 3.3 of {{!RFC8078}}: To mitigate a possible on-path
attacker, it looks up the KEY RRset at the child apex, querying each
of the delegation's nameservers from multiple vantage points, at
multiple times. The lookups MUST use TCP or, where the nameserver
supports it, an encrypted transport such as DoT {{?RFC7858}} or DNS
over QUIC (DoQ) {{?RFC9250}}. Validation succeeds if the KEY RRset is
consistent over time and space and contains the key received in the
bootstrap UPDATE.  This method provides no cryptographic
authentication of the key and is NOT RECOMMENDED (see
{{sec-bootstrap}}).

### Manual Bootstrap {#manual}

Manual bootstrap may in various cases be the preferred method,
especially in the case of non-registry parents with a small number of
child delegations. In those cases there is by definition some
mechanism in place to communicate information from the child to the
parent (email, a web form, etc.), which can also be used for
validating the key received in the bootstrap UPDATE. "Manual" refers
to the key being validated by means outside the DNS; such means may
themselves be automated (e.g., a provisioning interface).

## Publishing Supported Bootstrap Methods {#publishing}

To allow child zone operators to find out which bootstrap methods are
supported, the operator of an UPDATE Receiver MAY publish an SVCB
record {{!RFC9460}} at the {target} of the DSYNC record, announcing
the capabilities of that UPDATE Receiver. The DSYNC record is the
entry point for this use, in the role that an AliasMode SVCB record
has in Section 3 of {{!RFC9460}}; the SVCB record is therefore looked
up at the {target} itself, without additional prefixes. The record
MUST be in ServiceMode with TargetName ".". The UPDATE Receiver is
always reachable over TCP at the {target} and port of the DSYNC
record.

An UPDATE Receiver that also accepts UPDATEs over an encrypted
transport MAY announce this in the same SVCB record with the "alpn"
SvcParamKey, as for DNS servers in {{!RFC9461}}: "dot" for DoT,
"doq" for DoQ, and "h2" or "h3" together with "dohpath" for DoH. The
"port" SvcParamKey, if present, gives the port of these transports;
otherwise each uses its default port. A child that supports none of
the announced transports, or cannot reach them, uses TCP.

The set of supported bootstrap methods is carried in the `bootstrap`
SvcParamKey. Its value is a list of one or more method numbers from
the registry in {{iana-tokens}}. The initial methods are 1
(`at-apex`, {{at-apex}}), 2 (`via-ns`, {{via-ns}}), 3 (`unsigned`,
{{unsigned}}), and 4 (`manual`, {{manual}}). In presentation format,
the value is a comma-separated list (Appendix A.1 of {{!RFC9460}})
of the methods' mnemonics, in arbitrary order and each at most once;
a method without a mnemonic known to the implementation is written
as its decimal number. In wire format, the SvcParamValue is a
sequence of method numbers, one octet each, in arbitrary order; an
empty SvcParamValue is malformed. A child MUST ignore methods it does
not recognize. This document defines no other SvcParamKeys for this
use, and no key is automatically mandatory (Section 8 of
{{!RFC9460}}).

Example for a parent that operates an UPDATE Receiver that only
supports the secure automatic bootstrap methods `at-apex` and
`via-ns`; otherwise `manual` bootstrap is needed:

    *._dsync.example.  IN DSYNC ANY UPDATE 5302 updater.example.
    updater.example.   IN SVCB 1 . bootstrap="at-apex,via-ns,manual"

## Rolling the SIG(0) Key and Re-bootstrapping {#rollover}

Once the UPDATE Receiver has the key, the child can update it via a
DNS UPDATE just like updating the NS RRset, the DS RRset or the glue
in the parent zone. Such an UPDATE differs from a bootstrap UPDATE
only in the key that signs it: it is signed with the currently trusted
key instead of the key that it adds, and the new key is therefore
trusted without further validation. (If the response to such an UPDATE
is lost, a retry signed with the old key results in BADKEY once the
rollover has been applied; the child should then switch to the new
key, and re-bootstrap only if that key is unknown as well.) The
decision of whether to allow SIG(0) key rollover via DNS UPDATE is
left as parent-side policy; the alternative is for the child to
re-bootstrap.

Sometimes things get out of sync in spite of all efforts (e.g., the
parent end losing the child public key, the child end losing the
private key, a host being restored to an earlier state, or a key
rollover that for some reason didn't sync correctly). A child can
check the state of its key at any time by sending a "null UPDATE":
an UPDATE with an empty Update Section (Section 2.5 of
{{!RFC2136}}), signed with its key. It changes nothing, so the
response only reflects the state of the key ({{responses}}):
NOERROR if the key is trusted, BADKEY if it is unknown, and REFUSED
if it is known but not trusted. On BADKEY, the child bootstraps the
key again by the same mechanism as used initially ({{bootstrap}});
this needs neither a separate state nor operator action. If null
UPDATEs keep receiving REFUSED long after a bootstrap UPDATE, the
child MAY send the bootstrap UPDATE again, which queues the key for
validation anew.

## Mutual Authentication {#mutual-authentication}

In order to protect against forged responses (see {{sec-responses}}),
the UPDATE Receiver SHOULD also maintain a SIG(0) key pair and use its
private key to sign responses to the child. The SIG(0) signature of a
response also covers the request (Section 3.1 of {{!RFC2931}}), which
binds the response to the UPDATE that it answers. An UPDATE Receiver
that publishes a KEY record at its {target} MUST sign all its
responses.

An UPDATE Receiver that signs its responses MUST use the {target} of
the DSYNC record as the signer name and MUST publish its public SIG(0)
key as a KEY record at that name (Section 3 of {{!RFC2931}}).
Example:

    *._dsync.example.  IN DSYNC ANY UPDATE 5302 updater.example.
    updater.example.   IN KEY ...

The child needs to acquire and validate the UPDATE Receiver's public
SIG(0) key before it can verify signed responses. The key is trusted
if both the KEY RRset and the DSYNC RRset from which the {target} was
learned are DNSSEC-secure. Otherwise, manual bootstrap is
required. The same out-of-band mechanisms available for bootstrapping
the child key (email, web form, etc.) may be used.

A child that trusts the UPDATE Receiver's key MUST disregard
responses that do not carry a valid signature made with that key (see
{{sec-responses}}).

An UPDATE Receiver that rolls its key SHOULD publish the new key at
least one TTL of the KEY RRset before signing with it. A child whose
check of a response signature against the trusted key fails SHOULD
fetch and validate the KEY RRset at the {target} again, and check the
signature against the result, before disregarding the response.

# Operational Considerations

The DNS UPDATE based mechanism for automatic synchronization shifts
most of the effort to the child side. It is the child that is
responsible for detecting the need to update the delegation
information in the parent zone, and it is the child rather than the
parent that computes what records should be added or removed. For the
UPDATE Receiver, authentication of a request is restricted to
validation of a single DNS message.

Note that this is a shift of complexity, not an elimination of it.
The receiver-side policy checks, audit trail, and integration with
the parent's provisioning system are still required, just as they
are for CDS/CDNSKEY/CSYNC processing, and SIG(0) keys need to be
managed on both sides.

When the registrant-registrar-registry model is used, a likely model
is that the target of the DNS UPDATE is operated by the registrar (or
possibly that the DNS UPDATE is forwarded to the registrar). The
registrar performs its normal verifications of a change and then
transforms the update into an Extensible Provisioning Protocol (EPP)
{{?RFC5730}} transaction to communicate it to the registry. Note that
a SIG(0) signature covers the entire message including its header; a
forwarded UPDATE therefore has to reach the registrar unmodified
(including its message ID) for the signature to remain verifiable. For
the child to find its registrar's UPDATE Receiver, the registry
publishes a child-specific DSYNC record with that receiver as the
target (Section 3.2 of {{!RFC9859}}; see Example 2 in {{locating}}).

When a DS RRset is updated, the recommendation to temporarily reduce
its TTL in order to allow for rollback (Recommendation 2 in Section
4.1 of {{!RFC10026}}) applies regardless of how the update was
requested.

The DS RRset may also be changed through other channels, such as
the registrar's interface or CDS/CDNSKEY processing. The
recommendations of Section 7 of {{!RFC10026}} on multiple
submitting parties and the suspension of automation then apply to
DS changes made via this mechanism as well.

# Implementation Status

\[RFC Editor: please remove this section before publication, as well
as the reference to RFC 7942.\]

This section records the status of known implementations of the
protocol defined by this specification at the time of posting of
this Internet-Draft, and is based on a proposal described in
{{?RFC7942}}. The description of implementations in this section is
intended to assist the IETF in its decision processes in
progressing drafts to RFCs. Please note that the listing of any
individual implementation here does not imply endorsement by the
IETF. Furthermore, no effort has been spent to verify the
information presented here that was supplied by IETF contributors.
This is not intended as, and must not be construed to be, a
catalog of available implementations or their features. Readers
are advised to note that other implementations may exist.

According to RFC 7942, "this will allow reviewers and working
groups to assign due consideration to documents that have the
benefit of running code, which may serve as evidence of valuable
experimentation and feedback that have made the implemented
protocols more mature. It is up to the individual working groups
to use this information as they see fit".

tdns
: Organization: The Swedish Internet Foundation. Implements both the
  child side and the UPDATE Receiver: bootstrap by at-apex, via-ns
  and, as an option, unsigned; SVCB publication; signed
  responses. Written in Go, BSD 2-Clause license,
  <https://github.com/johanix/tdns>. Contact: Johan Stenstam.
  tdns is the reference implementation of this document. It
  implements -02 and is being updated to this version.

# Security Considerations

The UPDATE Receiver MUST verify the authenticity of the DNS UPDATE and
then do the same checks and verifications as for CDS/CDNSKEY/CSYNC
processing ({{processing}}).  The difference is only in the
authentication: a single SIG(0) signature by a key that the UPDATE
Receiver trusts vs DNSSEC signatures that chain back to a DNSSEC trust
anchor that the validator trusts.

## Power of the SIG(0) Key {#sec-power}

A trusted child SIG(0) key permits complete takeover of the
delegation: its holder can point the delegation to nameservers of
their choice and replace or remove the DS RRset. As the DNS-based
bootstrap methods rely on what the delegation's nameservers serve, the
holder can then also bootstrap a new key, so that legitimate control
cannot be regained via (re-)bootstrapping. In effect, the SIG(0) key
is more powerful than the child's DNSSEC keys. Consequently:

* The child's SIG(0) private key needs to be protected at least as
  well as the key signing key (KSK) of the child zone.

* Parent-side entities SHOULD notify the points of contact known to
  them of delegation changes made via this mechanism through an
  independent channel (see also Section 5 of {{!RFC10026}}), and MAY
  apply additional checks (such as a confirmation through that
  channel) to an UPDATE that removes the DS RRset or replaces the
  entire NS RRset.

* Changes to NS and glue records MUST NOT be applied while a
  registration lock prohibiting such changes is in effect (such as the
  EPP statuses clientUpdateProhibited and serverUpdateProhibited
  {{?RFC5731}}). DS changes are instead handled as recommended for
  automated DS maintenance in Section 6.1 of {{!RFC10026}}.

## Authorization Scoping

The name-scoping rule of {{processing}} binds the authority to change
a child's delegation to possession of a key bootstrapped specifically
for that child, and prevents one child (or one compromised key) from
altering the delegation of another. A key that is authorized for many
children (such as a registrar's key) is a high-value target.

## SIG(0) Key Bootstrap {#sec-bootstrap}

The trust the UPDATE Receiver places in a child's SIG(0) key is only
as strong as the bootstrap method used to acquire it.

The `at-apex` method derives trust from the child zone's DNSSEC chain
of trust. The `via-ns` method derives it from the chains of trust of
the signaling domains. As in {{!RFC9615}}, whose Security
Considerations apply, trust is thus placed in the operators of the
zones containing the child's nameserver hostnames.

These methods accept any key found in the KEY RRset at the child apex,
regardless of the purpose for which it was published there. Whoever
holds the private key for any key in that RRset can thus acquire
control over the delegation. Children therefore need to ensure that
the apex KEY RRset only contains keys whose holders are meant to have
that authority.

The `unsigned` method does not provide such authentication. It
authenticates only the current operator of the child's authoritative
servers, not the registrant: an attacker who controls (or is on-path
to all of) the child's authoritative name servers can present a chosen
KEY and thereby gain lasting control over the delegation, including
its NS RRset.  That is a risk introduced by this mechanism: these
children have no other automated way to change the delegation, and a
temporary ability to manipulate responses becomes permanent control.
The method's strength against on-path attackers increases with the
number and diversity of vantage points used. It remains the weakest of
the defined bootstrap methods, which is why {{unsigned}} recommends
against it; for DS provisioning, {{!RFC9615}} (which updates
{{!RFC8078}}) likewise establishes authenticated bootstrapping as
preferred over the methods of Section 3 of {{!RFC8078}}.

An attacker able to forge the SVCB record announcing the supported
bootstrap methods ({{publishing}}) could attempt a downgrade -
steering a child toward the weaker `unsigned` method, i.e., keeping it
from publishing its key as needed for a stronger one. The SVCB record
SHOULD be published in a DNSSEC-signed zone so that children can
detect such tampering.

## Authenticating Responses {#sec-responses}

Responses from the UPDATE Receiver are authenticated only when the
receiver signs them with its own SIG(0) key and the child has
validated that key (see {{mutual-authentication}}). An attacker able
to inject unauthenticated responses can, for example, falsely report a
key as unknown and trigger unnecessary re-bootstrap, forge a NOERROR
response so that the child stops retrying, or forge error responses so
that the child gives up. This is a denial/disruption risk rather than
an integrity risk: it cannot cause an unauthorized delegation
change. Whether to act on unauthenticated responses when receiver-key
trust cannot be established is subject to local policy.

## Authenticity of the DSYNC RRset

The DSYNC lookup is validated if DNSSEC is enabled (Section 4.1 of
{{!RFC9859}}), but zones containing DSYNC records are not required to
be signed. An attacker able to spoof the DSYNC response can direct the
child's UPDATEs to a target of their choice. This does not enable
unauthorized changes, but the attacker can withhold an UPDATE from the
UPDATE Receiver, or deliver it at a later time within the validity
period of its signature.

## Replay {#replay}

A DNS UPDATE in this mechanism is protected by its SIG(0) signature,
whose validity is bounded by the inception and expiration times of
the signature (Section 3.3 of {{!RFC2931}}). To limit the value of a
captured UPDATE to an attacker, the UPDATE Receiver applies the
following rules, responding with RCODE BADTIME to an UPDATE that it
rejects ({{processing}}):

* The UPDATE Receiver MUST reject an UPDATE if its current time is
  not between the signature's inception and expiration times.

* It SHOULD also reject an UPDATE whose inception time is more than 5
  minutes in the past, or whose expiration time is more than 5 minutes
  in the future (Section 3.3 of {{!RFC2931}}).

* Within that window, a captured UPDATE can still be replayed, for
  example to revert a change made by a subsequent UPDATE. As
  specified for TSIG in Section 5.2.3 of {{!RFC8945}}, the UPDATE
  Receiver therefore SHOULD remember the inception time of the most
  recent UPDATE that it accepted for a key, and reject any UPDATE
  signed by that key with an earlier inception time. (An identical
  retransmission, e.g., after a lost response, thus remains
  acceptable.)

Capturing an UPDATE for replay requires an on-path position. When
the UPDATE is carried over an encrypted transport ({{sending}}),
even that is not sufficient.

## Denial of Service {#dos}

The UPDATE Receiver is a potential target for denial-of-service
attacks. It is however possible to have a very strict rate-limiting
policy based on the observation that no child zone should have a
legitimate need to change its delegation information frequently.  Null
UPDATEs ({{rollover}}) change nothing and MAY be rate-limited
separately, so that checking the key does not use up the allowance for
changes. A child SHOULD back off exponentially between null UPDATEs
while the response stays the same.  Furthermore, as the location of
the UPDATE Receiver can be separated from any parent name server even
in the worst case the only service that can be subject to an attack is
the UPDATE Receiver itself; other methods of updating delegation
information remain available.

Bootstrap UPDATEs are not authenticated. Each of them causes the
UPDATE Receiver to keep state and to send validation queries (from
several vantage points, for the `unsigned` method), and limits per
child do not help against an attacker who cycles through child names.
UPDATE Receivers therefore MUST bound the resources spent on bootstrap
processing, e.g., by rate limiting per source address, by bounding the
number and lifetime of "known" keys (evicting old ones rather than
refusing new ones, so that a child's own bootstrap cannot be blocked),
and by refusing bootstrap UPDATEs for names that are not delegated.

An UPDATE Receiver that signs its responses spends one signature per
response, also for requests that fail authentication. It MAY
therefore drop a request that exceeds a rate limit instead of
answering it.

## Choice of SIG(0) Signature Algorithm

SIG(0) keys and signatures use the algorithm numbers of DNSSEC
{{DNSKEY-IANA}}. The recommendations recorded in that registry
{{!RFC9904}} apply to this mechanism as well: a child MUST NOT use an
algorithm listed as "MUST NOT" in the "Use for DNSSEC Signing" column
(such as RSAMD5), and UPDATE Receivers MUST NOT accept keys of such an
algorithm. For interoperability, UPDATE Receivers SHOULD support the
algorithms listed as "MUST" in the "Implement for DNSSEC Signing"
column.

As the child's SIG(0) public key is, in the common case, discoverable
in DNS, an adversary capable of breaking the signature algorithm of
the SIG(0) key from the public key alone can forge DNS UPDATEs to the
parent UPDATE Receiver and substitute arbitrary delegation
information.  As the DNS UPDATEs described in this document are
infrequent and never carried over unencrypted UDP ({{sending}}), this
path imposes no significant wire-size constraint on the SIG(0)
signature; the size of the public key matters somewhat more, as KEY
RRsets are retrieved with ordinary queries during bootstrap. The
larger keys and signatures of post-quantum algorithms are thus less of
a deployment obstacle here than for DNSSEC in general, provided that
the UPDATE Receiver supports them.

## Privacy Considerations

The delegation information conveyed by this mechanism is intended for
publication in the DNS. The Extended DNS Errors of {{responses}}
reveal the bootstrap state of a key, but only to senders that can
produce a valid signature with it; the sensitivity of
this information is low.

# IANA Considerations {#iana}

## DSYNC Scheme

IANA is requested to assign a new scheme value in the "DSYNC: Location
of Synchronization Endpoints" registry as follows:

| RRtype | Scheme (Mnemonic) | Purpose               | Reference       |
| ------ | ----------------- | --------------------- | --------------- |
| ANY    | TBD (UPDATE)      | Delegation management | (this document) |

## Underscored Node Name

IANA is requested to add the following entry to the
"Underscored and Globally Scoped DNS Node Names" registry
{{!RFC8552}}:

| RR Type | _NODE NAME | Reference       |
| ------- | ---------- | --------------- |
| KEY     | _signal    | (this document) |

## SVCB SvcParamKey `bootstrap`

IANA is requested to register a new SvcParamKey in the "DNS SVCB
Service Parameter Keys (SvcParamKeys)" registry {{!RFC9460}}:

| Number | Name      | Meaning                                | Reference       | Change Controller |
| ------ | --------- | -------------------------------------- | --------------- | ----------------- |
| TBD    | bootstrap | SIG(0) key bootstrap methods supported | (this document) | IETF              |

Its format is defined in {{publishing}}.

## DSYNC SIG(0) Bootstrap Mechanisms Registry {#iana-tokens}

IANA is requested to create a new registry, "DSYNC SIG(0) Bootstrap
Mechanisms", in the "Domain Name System (DNS) Parameters" registry
group, to hold the method numbers that may appear in the value of
the `bootstrap` SvcParamKey. Each entry has a number (0-255), a
mnemonic, a brief description, and a reference. The registration
policy is Specification Required ({{!RFC8126}}). Values 0 and 255
are reserved.

The designated expert checks that a new mnemonic is short, consists
only of lowercase letters, digits and "-", and is not already
registered, and that the specification describes how the child
publishes its key and how the UPDATE Receiver validates it.

The initial contents are:

| Number | Mnemonic | Description                                          | Reference       |
| ------ | -------- | ---------------------------------------------------- | --------------- |
| 0      |          | Reserved                                             | (this document) |
| 1      | at-apex  | KEY published, DNSSEC-signed, at the child zone apex | (this document) |
| 2      | via-ns   | KEY co-published under `_sig0key.{child}._signal.{nameserver}` in signed nameserver zones | (this document) |
| 3      | unsigned | RFC 8078-style multiple-vantage-point acceptance     | (this document) |
| 4      | manual   | Out-of-band / manual bootstrap                       | (this document) |
| 5-254  |          | Unassigned                                           |                 |
| 255    |          | Reserved                                             | (this document) |

## Extended DNS Error Codes

IANA is requested to register three new Extended DNS Error codes
(see {{responses}}) in
the "Extended DNS Error Codes" registry {{!RFC8914}}:

| INFO-CODE | Purpose                                          | Reference       |
| --------- | ------------------------------------------------ | --------------- |
| TBD       | SIG(0) key known but not yet trusted             | (this document) |
| TBD       | SIG(0) key known but validation failed           | (this document) |
| TBD       | Automatic SIG(0) bootstrap not supported; manual bootstrap required | (this document) |

# Acknowledgements

* Mark Andrews provided the initial inspiration for experimenting with
  the combination of the location mechanism of {{!RFC9859}} and DNS
  UPDATEs across zone cuts.

* Stefan Ubbink pointed out the need to cater for re-bootstrapping
  when parent and child get out of sync.

* David Blacka, Donald Eastlake, Karl Dyson, Ziyue Dang, Songwu Lu,
  Lixia Zhang and Michael Richardson reviewed earlier versions; their
  comments improved this document considerably.

--- back

# Change History (to be removed before publication)

* draft-ietf-dnsop-delegation-mgmt-via-ddns-03

> Editorial rewrite for conciseness. Motivation, applicability and the
> NOTIFY/UPDATE comparison are folded into the Introduction;
> duplicated statements (in particular on key deletion during
> bootstrap) are stated once.

> Aligned the bootstrap method for children with nameservers in signed
> zones with the validation procedure of RFC 9615, and renamed its
> token from `at-ns` to `via-ns`. Removed the HSYNCPARAM text.

> Acceptance checks now reference RFC 9975 and RFC 10026. The UPDATE
> Receiver's key is trusted only if the DSYNC RRset is DNSSEC-secure,
> too. UPDATEs include an OPT record so that BADKEY and Extended DNS
> Errors can be returned. Renamed "Scalability Considerations" to
> "Operational Considerations".

> Fixed examples (wildcard DSYNC owner names, ServiceMode SVCB record,
> reserved example names) and IANA table formats; dropped references
> not needed for the specification.

> Further technical corrections: the Zone Section names the parent
> zone; RRtype ANY is an addition to the values of RFC 9859; UPDATE
> Receivers support SIG(0) over TCP; changes are limited to owner
> names at or below the child; NS and glue checks by reference to RFC
> 7477; DS removal; parent chooses TTLs; response to a bootstrap
> UPDATE; Extended DNS Errors are diagnostic only (RFC 8914); signer
> name and KEY record of the UPDATE Receiver per RFC 2931; the
> unsigned method requires proof that no DNSSEC-based method is
> available, and cannot supersede a key validated otherwise; unsigned
> responses are disregarded once the UPDATE Receiver's key is trusted;
> spoofed DSYNC responses; signature time window and replay rule as
> in RFC 8945.

> The unsigned bootstrap method is NOT RECOMMENDED.

> Addressed the SECDIR review (Donald Eastlake): Security
> Considerations on the power of the SIG(0) key (key protection,
> notifications, registration locks), on other keys in the apex KEY
> RRset, on the new risk of the unsigned method, on forged responses,
> on bootstrap UPDATEs as a denial-of-service vector, and on privacy;
> replay protection within the signature time window; algorithm
> recommendations per RFC 9904; alternative authorization schemes need
> equivalent per-child strength; explicit handling of in-domain
> nameservers for via-ns; TCP or encrypted transport for the unsigned
> method; the KEY RRset is state of the UPDATE Receiver.

> Addressed implementation feedback from Karl Dyson: UPDATEs MUST
> include an OPT record (FORMERR otherwise), as BADKEY, BADTIME and
> Extended DNS Errors cannot be returned without EDNS(0); BADTIME for
> signatures outside the time window; REFUSED when the signature of a
> trusted key does not verify. The processing section now lists the
> checks in order, with the response for each failure.

> Addressed the DNSDIR review (David Blacka): the document defines no
> new message format, but the UPDATE Receiver's processing differs
> from RFC 2136; the DSYNC lookup is described directly; an UPDATE
> MUST NOT mix delegation and KEY changes; clarified how via-ns
> relates to at-apex, how a key rollover differs from a bootstrap
> UPDATE, and how a child finds a registrar's UPDATE Receiver.

> Added Peter Thomassen as an author.

> At-apex bootstrap requires the KEY RRset from every nameserver of
> the delegation, DNSSEC-secure and identical, as RFC 9975 requires
> for CDS/CDNSKEY; a nameserver that does not respond is retried, not
> dropped. The UPDATE Receiver selects the bootstrap method, which
> follows from the DNSSEC status of the child.

> Defined the presentation and wire formats of the `bootstrap`
> SvcParamKey, and how its SVCB record is found: at the DSYNC target,
> with the DSYNC record in the role of an AliasMode SVCB record.
> Addressed the IANA early review: current name of the SvcParamKeys
> registry, registry group of the new token registry, and guidance for
> its designated expert.

> UPDATEs MUST NOT be carried over unencrypted UDP. A child can name
> an agent domain in an EDNS0 Report-Channel option, to which the
> UPDATE Receiver reports failures after a NOERROR response (RFC
> 10026). An UPDATE Receiver that publishes a KEY signs all its
> responses, and pre-publishes a new key before a roll.

> Stated that SIG(0) uses KEY, not DNSKEY, records (WGLC comment by
> Michael Richardson). Added an Implementation Status section.
> Updated the Acknowledgements.

> Bootstrap methods are numbers (one octet each) with mnemonics, in
> a registry of numbers.

> A child checks the state of its key with a null UPDATE (empty
> Update Section) and bootstraps again on BADKEY; there is no
> separate re-bootstrap step. Null UPDATEs change nothing, are
> answered by the UPDATE Receiver itself and may be rate-limited
> separately. The KeyState option is no longer referenced.

> An UPDATE Receiver can announce encrypted transports with "alpn"
> in its SVCB record; TCP stays mandatory.

> Later documents may extend the scope; RFC 10026 Section 7
> applies when the DS also changes through other channels;
> replay needs an on-path position; dropped the remark on PQ
> code point assignment.

> At-apex validation fails if not all nameservers have answered by
> the time the UPDATE Receiver stops retrying. The Report-Channel
> agent domain must be at or below an NS hostname of the
> delegation, as for NOTIFY; the report query names the child zone
> and the types of the failed RRsets. Failed bootstrap validations
> are reported. The Denial of Service section covers the cost of
> signing responses. A child that trusts the UPDATE Receiver's key
> MUST disregard unsigned responses.

* draft-ietf-dnsop-delegation-mgmt-via-ddns-02

> Restructured Section Management of SIG(0) Public Keys to expose the
> two-direction bootstrap symmetry: Section Mutual Authentication now
> motivates a single Section Bootstrapping SIG(0) Public Keys section
> with subsections for the child's key and the UPDATE Receiver's
> key.

> Added Section Choice of SIG(0) Signature Algorithm covering the case
> for adopting a PQ-safe algorithm on this path once available.

> Added Section Operator coordination via HSYNCPARAM (a `pubkey` key in
> the HSYNCPARAM record from draft-leon-dnsop-signaling-zone-owner-intent)
> for the at-ns bootstrap method, and an IANA request for a
> (KEY, _signal) entry in the RFC 8552 registry.

> Added baseline retry policy for missing UPDATE responses, plus
> minor structural and editorial polish.

* draft-ietf-dnsop-delegation-mgmt-via-ddns-01

> Large number of editorial nits addressed (thanks to Yorgos Thessalonikefs)

> Replaced the hand-waving "Mutual Authentication" section with a
> concrete specification for where the UPDATE Receiver publishes its
> SIG(0) public key and how the child validates it (DNSSEC validation
> or manual bootstrap).
>
> Moved "Communication Between Child and Parent UPDATE Receiver" and
> "Mutual Authentication" to directly after the child key bootstrap
> sections, so that the motivation (KeyState communication) directly
> precedes the solution (mutual authentication via the parent's SIG(0)
> key).
>
> Removed the policy inquiry references that were made obsolete by
> the SVCB "bootstrap" SvcParamKey mechanism.
>
> Moved Terminology to the Introduction and added definitions for
> UPDATE Receiver and Bootstrap.
>
> Expanded the abstract to describe the proposed mechanism.

* draft-ietf-dnsop-delegation-mgmt-via-ddns-00

> Re-submitted as a WG document after adoption.

* draft-johani-dnsop-delegation-mgmt-via-ddns-06

> Added the more secure bootstrap of the SIG(0) public key based on
> RFC9615 in addition to the original mechanism based on RFC8078.

> Replaced references to the draft on generalized notifications with
> a reference to RFC9859.

* draft-johani-dnsop-delegation-mgmt-via-ddns-05

> Fixed typos in the KeyState OPT section.

> Added a section on mutual authentication.

> Fixed spelling errors.

* draft-johani-dnsop-delegation-mgmt-via-ddns-04

> Reworked the section on automatic bootstrapping a la RFC8078.

> Added a section on re-bootstrapping the SIG(0) key with the parent
> after problems.

> Added text on the importance of augmenting error responses using EDE
> (RFC8914).

> Added text on the insufficiency of RFC8914 for child-to-parent
> communication and a reference to the (upcoming) draft on a new OPT
> code to alleviate this. 

* draft-johani-dnsop-delegation-mgmt-via-ddns-03

> Update the draft based on the excellent dnsdir review of 
> draft-ietf-dnsop-generalized-notify-01 by Patrick Mevsek.

> Expand the section on alternatives for initial bootstrap
> to suggest a mechanism similar to what is used for automatic
> bootstrap of DNSSEC signed delegations via multiple queries
> for child the CDS RRset.

> Added a section on scalability considerations.

> Expanded the Security Considerations section with a paragraph on
> the potential for DDOS attacks aimed at the UPDATE Receiver.

* draft-johani-dnsop-delegation-mgmt-via-ddns-02

> Update the references to the (updated) I-D for generalized
> notifications.

> Remove duplicated descriptions between the two drafts. It is
> sufficient that the generalized notification draft describes the
> mechanics.

* draft-johani-dnsop-delegation-mgmt-via-ddns-01

> Change the RRtype from the original "NOTIFY" to the proposed "DSYNC"

> Expand the description of how to interpret different RCODE responses
> to the UPDATE. Expand the description of bootstrapping
> alternatives. Change the mnemonic of the RR type used from "NOTIFY"
> to "DSYNC" in the examples.

* draft-johani-dnsop-delegation-mgmt-via-ddns-00

> Initial public draft.
