# yapless-address

Where the yapless service is now: `address.json` (schema: `contracts/v1/address.schema.json` of the
project) and a page that takes a browser there — https://hashfoundry.github.io/yapless-address/

The file is rewritten by `scripts/node/service.py` when a node is started or deleted. The address
alone lets no one in: the service asks for its token.
