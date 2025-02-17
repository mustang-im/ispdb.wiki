### MX Record Validation

1. The script reads the XML files for only the `emailProvider` ID and the `domains` listed
2. The script checks for the MX record using the [Node's dns MX resolver](https://nodejs.org/api/dns.html#dnsresolvemxhostname-callback) but only the first record is retrieved
3. The script checks for the MX record using [Thunderbird's MX service](https://mx.thunderbird.net/dns/mx/) but only the first record is retrieved
4. Extracts the base domain name from the retrieved MX records in Step 2-3
5. Both MX record base domain names must match the `emailProvider` otherwise an error is thrown
6. Invalid domains are written to a csv containing the `emailProvider`, MX records, error description
