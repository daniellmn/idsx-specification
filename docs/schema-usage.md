# Schema usage

The two IDSX entrypoints are XML Schema 1.0 documents. Both import the official buildingSMART IDS 1.0 XSD directly. An XML validator must resolve the original IDS schema and its original dependencies.

## Namespaces and version markers

- IDSX: `https://w3id.org/idsx`.
- IDS: `http://standards.buildingsmart.org/IDS`.
- Engineering rule packages use `languageVersion="0.3"`; idiom libraries carry their own library identity and version.
- Allowed relationships use the IDSX document root `relationshipPackage` and `metadata/specVersion/simpleValue` equal to `0.3`.

The relationship document is not an ordinary IDS document. Its info, specifications, applicability and requirements envelopes are IDSX elements. Applicability extends the original IDS applicability type; contiguous native requirement facets are enclosed in `idsx:idsRequirements`, which uses the original IDS requirements type. The inner standard facets and their standard children retain the IDS namespace. For native facet selectors declared locally in IDSX, the outer element is IDSX and its native typed content remains IDS-qualified.

The optional relationship metadata element `generationSource` accepts `machine-generated` or `human-authored` (as its `idsx:simpleValue`). It describes provenance, not the correctness or approval of rules.

Legacy IDSX documents are not automatically valid against the 0.3 native schemas. Migrate copies, not original files. Select the matching profile explicitly.

## Permanent schema identifiers

Use the versioned public schema location for the corresponding profile in `xsi:schemaLocation`. The namespace remains `https://w3id.org/idsx` (no trailing slash).

| Profile | Canonical schema location |
| --- | --- |
| Engineering rules and idiom libraries | `https://w3id.org/idsx/0.3/engineering-rules.xsd` |
| Allowed relationships | `https://w3id.org/idsx/0.3/allowed-relationships.xsd` |

These URLs resolve to immutable schema files in public commit `a613583e95cee60d545764f68e96cca72bcba09b`. For offline use, select a trusted local copy of the matching schema and verify its SHA-256 (engineering rules: `347884ff352c3176c991e306bf8caec6aab7b879260543ca022c158aee3ef88e`; allowed relationships: `6224d6d74ec51c6a9c755693e918efc01ac2e73dc884bc235aa2d7317c3f1ced`). The document's schema location is a hint, not authority to download arbitrary resources during validation. The original IDS dependency resolution below still applies.

## Dependency resolution

The imported URI is a versioned official IDS location, not a bundled copy. Fetch official resources over HTTPS and verify their expected versions and integrity; use an XML catalog or processor-supported resource mapping for offline validation. Preserve the original bytes and namespaces.

Some XML Schema processors cannot resolve all upstream imports by default. In particular, an explicit schema-instance import can conflict with built-in schema-instance declarations in libxml2. An offline processor can leave that location hint unresolved while retaining its intrinsic declarations. Do not supply a generated replacement schema or modify the third-party documents. Generic unconfigured online resolution is processor-dependent.

Schema validity is not a claim of engineering conformance. Implementations must separately validate semantic constraints, evidence, applicability and supported execution features. Unsupported or unresolved evaluations must not be treated as compliance.

## Reproducible standalone validation

Automatic network imports may fail (for example, HTTP 403 from the official IDS endpoint in some clients). The following example uses the independent `xmlschema` package and its standard URI mapper, without an IDSX-specific checker or modified dependency schema. It downloads and verifies the expected official resource bytes before compiling either entrypoint offline. The intrinsic schema-instance namespace is handled by the validator's built-in resources. A hash mismatch is a reason to review the upstream resource, not bypass integrity verification.

From the root directory containing the release files, in a Python 3.11 virtual environment, install `xmlschema==4.3.2`. Save and run the following example as Python code from that directory. Internet access is needed only for the explicit initial downloads. The downloaded resources are temporary and are not part of the distributed IDSX files.

```python
from hashlib import sha256
from pathlib import Path
from tempfile import TemporaryDirectory
from urllib.parse import urlsplit
from urllib.request import Request, urlopen

import xmlschema

resources = {
    "https://standards.buildingsmart.org/IDS/1.0/ids.xsd": (
        "ids.xsd",
        "8975dc18bd18f08a345a430a22bf317a54d94671b7db01400042fa43b6c0d1f3",
    ),
    "https://www.w3.org/2001/xml.xsd": (
        "xml.xsd",
        "61960fb3131e38022caad5360e2f33a3382578ab3c80cd58bd74320ede61b20c",
    ),
    "https://www.w3.org/2001/XMLSchema.xsd": (
        "XMLSchema.xsd",
        "e767a159c179bd6e4dc2bac2a63a62f50cbd027ec19d6b5cc9eb1c2f33e0cb2e",
    ),
}
with TemporaryDirectory() as tmp:
    mapper = {}
    for url, (name, digest) in resources.items():
        request = Request(url, headers={
            "User-Agent": "IDSX-schema-setup/0.3",
            "Accept": "application/xml,text/xml,*/*",
        })
        with urlopen(request, timeout=15) as response:
            final = urlsplit(response.geturl())
            if final.scheme != "https" or final.hostname != urlsplit(url).hostname:
                raise ValueError("Unexpected download destination")
            data = response.read(1024 * 1024 + 1)
        if len(data) > 1024 * 1024 or sha256(data).hexdigest() != digest:
            raise ValueError("Unexpected official resource bytes: " + name)
        path = Path(tmp) / name
        path.write_bytes(data)
        for alias in (url, url.replace("https:", "http:", 1)):
            mapper[alias] = path.resolve().as_uri()

    for profile in ("engineering-rules", "allowed-relationships"):
        schema = xmlschema.XMLSchema10(
            "schema/idsx-" + profile + ".xsd",
            allow="local", defuse="remote",
            use_fallback=True, uri_mapper=mapper,
        )
        schema.validate("examples/" + profile + ".idsx")
        print(profile + ": VALID")
```

Expected output:

```text
engineering-rules: VALID
allowed-relationships: VALID
```
