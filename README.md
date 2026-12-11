# DNS Delegation Management via Dynamic Update

This is the working area for the DNSOP WG Internet-Draft, "DNS Delegation Management via DDNS".

## Contributing

Contributions can be made by creating pull requests.
The GitHub interface supports creating pull requests using the Edit (✏) button.

## Command Line Usage

To make the XML file for submission, set `D` to the draft's file name
without the extension and run:

```
D=draft-ietf-dnsop-delegation-mgmt-via-ddns-03
kramdown-rfc $D.md > $D.v2.xml
xml2rfc --v2v3 $D.v2.xml -o $D.xml && rm $D.v2.xml
perl -CSD -pi -e 's/\x{00A0}/&#160;/g' $D.xml
```

kramdown-rfc writes some v2 elements (`<list>`, `<texttable>`,
`<spanx>`) even in v3 mode; xml2rfc's `--v2v3` turns them into v3
elements, which idnits3 expects. The `perl` line writes the no-break
spaces that `--v2v3` puts in empty table cells back as `&#160;`, so the
file stays ASCII apart from author names.

Upload `$D.xml`. To look at the text version first:

```
xml2rfc --text --no-pagination $D.xml
```
