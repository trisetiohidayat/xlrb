---
title: XBRL Security — Digital Signatures & Authentication
date: 2026-04-12
tags: [xbrl, security, digital-signatures, xml-signature, authentication, authenticity]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-IDXnet-Submission], [Inline-XBRL], [ESEF]]
---

# XBRL Security — Digital Signatures & Authentication

**Summary:** XBRL documents memerlukan digital signatures untuk memastikan authenticity dan integrity — bahwa dokumen benar-benar dari emiten yang claim dan tidak dimodifikasi setelah signature. ESEF mandatory memerlukan digital signatures. Memahami XML Digital Signature (XMLDSig) dan implementasinya dalam XBRL context adalah skill penting untuk developer yang membangun submission atau verification systems.

---

## Why XBRL Needs Digital Signatures

```
XBRL Security Concerns:
│
├── Integrity: dokumen tidak dimodifikasi setelah signature?
├── Authenticity: benar-benar dari emiten yang claim?
├── Non-repudiation: emiten tidak bisa menyangkal submission?
└── Regulatory compliance: regulator memerlukan signature

Without signatures:
- Malicious modification of XBRL facts could mislead investors
- False filings submitted under someone else's identity
- No legal accountability
```

---

## XML Digital Signature (XMLDSig)

XBRL uses W3C XML Digital Signature (XMLDSig) standard.

### Signature Structure

```xml
<ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
  <ds:SignedInfo>
    <ds:CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
    <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
    <ds:Reference URI="#xpointer(id('instance'))">
      <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
      <ds:DigestValue>Base64(SHA-256(instance))</ds:DigestValue>
    </ds:Reference>
  </ds:SignedInfo>
  <ds:SignatureValue>Base64(RSA-SHA256(SignedInfo))</ds:SignatureValue>
  <ds:KeyInfo>
    <ds:X509Data>
      <ds:X509Certificate>Base64(certificate)</ds:X509Certificate>
    </ds:X509Data>
  </ds:KeyInfo>
</ds:Signature>
```

### Signature Types

| Type | What it Signs | Use Case |
|------|-------------|----------|
| **Enveloping** | Signature inside document | XBRL instances (inside) |
| **Enveloped** | Document inside signature | ESEF iXBRL (signature wraps) |
| **Detached** | External reference | Taxonomies (separate file) |

---

## XBRL Signature Placement

### Plain XBRL Instance Signature

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xbrli:xbrl xmlns:xbrli="http://www.xbrl.org/2003/instance"
            xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
            id="xbrlInstance">

  <!-- ... contexts, units, facts ... -->

  <!-- Digital signature (appended after facts) -->
  <ds:Signature>
    <ds:SignedInfo>
      <ds:CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
      <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
      <ds:Reference URI="">
        <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
        <ds:DigestValue>
          a3RWdE9YZ3FZZGdaVk5nS0FPWmdRQT09
        </ds:DigestValue>
      </ds:Reference>
    </ds:SignedInfo>
    <ds:SignatureValue>
      MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC...
    </ds:SignatureValue>
    <ds:KeyInfo>
      <ds:X509Data>
        <ds:X509Certificate>
          MIIDXTCCAkWgAwIBAgIJAK...(emiten certificate)
        </ds:X509Certificate>
      </ds:X509Data>
    </ds:KeyInfo>
  </ds:Signature>

</xbrli:xbrl>
```

### iXBRL Enveloped Signature (ESEF)

ESEF requires enveloped signatures — signature is inside the XHTML:

```xml
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:ix="http://www.xbrl.org/2008/inlineXBRL"
      xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
<head>
  <!-- ... -->
</head>
<body>

  <!-- XBRL facts embedded -->
  <ix:nonFraction name="idx:Revenue"
    contextRef="current" unitRef="u-IDR">
    94,781,000
  </ix:nonFraction>

  <!-- Digital Signature (enveloped - inside the document) -->
  <ds:Signature Id="xmldsig-container" xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
    <ds:SignedInfo>
      <ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/REC-xml-c14n-20010315#WithComments"/>
      <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
      <ds:Reference URI=""
        Type="http://www.w3.org/2000/09/xmldsig#Object">
        <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
        <ds:DigestValue>...(hash of all content)</ds:DigestValue>
      </ds:Reference>
    </ds:SignedInfo>
    <ds:SignatureValue>...(signature value)</ds:SignatureValue>
    <ds:KeyInfo>
      <ds:X509Data>
        <ds:X509Certificate>...(signing certificate)</ds:X509Certificate>
      </ds:X509Data>
    </ds:KeyInfo>
    <ds:Object Id="xmldsig-object">
      <!-- Signed content marker -->
    </ds:Object>
  </ds:Signature>

</body>
</html>
```

---

## ESEF Signature Requirements (EU)

### Mandatory Requirements

ESEF Delegated Regulation requires:

```
1. Document signed with XAdES signature
   └── ETSI TS 101 903 (XAdES)
   └── Minimum: XAdES-BES (Basic Electronic Signature)

2. Signing certificate must be:
   ├── Qualified certificate (EU eIDAS)
   ├── Issued by trusted CA
   └── Contains: issuer name, serial number, validity dates

3. Certificate chain validated up to root CA

4. Timestamp required for long-term signature
   └── RFC 3161 trusted timestamp token

5. Commitment type indication
   └── Assertion: signer is authorized to sign on behalf of issuer
```

### XAdES Signature Levels

| Level | Description | ESEF Required |
|-------|-------------|-------------|
| XAdES-BES | Basic Electronic Signature | ❌ |
| XAdES-EPES | With policy identifier | ❌ |
| XAdES-T | With timestamp | ❌ |
| XAdES-C | With refs certs only | ❌ |
| XAdES-X | With refs certs + vals | ❌ |
| XAdES-X-L | Long form | ❌ |
| **XAdES-A** | Archival (all) | ✅ Minimum |
| **XAdES-AS** | Archive with timestamp | ✅ Recommended |

---

## Signature Verification

### Python Verification

```python
from lxml import etree
from OpenSSL import crypto
import hashlib, base64

def verify_xbrl_signature(instance_xml_path, ca_cert_path):
    """Verify XML digital signature on XBRL instance."""

    # Load document
    tree = etree.parse(instance_xml_path)
    root = tree.getroot()

    # Find signature element
    ns = {
        'ds': 'http://www.w3.org/2000/09/xmldsig#',
        'xbrli': 'http://www.xbrl.org/2003/instance',
    }
    sig_elem = root.find('.//ds:Signature', ns)
    if sig_elem is None:
        return {"valid": False, "error": "No signature found"}

    # Extract certificate
    cert_data = sig_elem.find('.//ds:X509Certificate', ns)
    if cert_data is None:
        return {"valid": False, "error": "No certificate in signature"}

    cert_pem = (
        b'-----BEGIN CERTIFICATE-----\n' +
        base64.b64decode(cert_data.text) +
        b'\n-----END CERTIFICATE-----'
    )
    x509 = crypto.load_certificate(crypto.FILETYPE_PEM, cert_pem)

    # Verify certificate against CA
    with open(ca_cert_path, 'rb') as f:
        ca_cert_pem = f.read()
    ca_x509 = crypto.load_certificate(crypto.FILETYPE_PEM, ca_cert_pem)

    store = crypto.X509Store()
    store.add_cert(ca_x509)
    store_ctx = crypto.X509StoreContext(store, x509)
    try:
        store_ctx.verify_certificate()
    except crypto.X509StoreContextError as e:
        return {"valid": False, "error": f"Certificate chain invalid: {e}"}

    # Verify signature
    from xmlsig import verify, context
    verify_ctx = context.SignatureContext()
    try:
        verify_ctx.verify(sig_elem, None)
        return {
            "valid": True,
            "issuer": x509.get_issuer().commonName,
            "serial": x509.get_serial_number(),
            "not_before": x509.get_not_before().decode(),
            "not_after": x509.get_not_after().decode(),
        }
    except Exception as e:
        return {"valid": False, "error": f"Signature invalid: {e}"}
```

### Arelle Signature Verification

```bash
# Arelle can verify signatures in XBRL instances
arelleCmdLine \
  --file instance.xml \
  --verifySignature \
  --certStore trusted-certs.pem
```

---

## Signing XBRL Documents

### Python Signing Script

```python
from lxml import etree
from OpenSSL import crypto
from datetime import datetime
import base64

def sign_xbrl_instance(instance_xml_path, output_path,
                       signing_cert_path, signing_key_path,
                       key_password):
    """
    Sign XBRL instance document with XML Digital Signature.
    Uses RSA-SHA256.
    """

    # Load signing key and certificate
    with open(signing_key_path, 'rb') as f:
        key_pem = f.read()
    pkey = crypto.load_privatekey(
        crypto.FILETYPE_PEM, key_pem, key_password.encode()
    )

    with open(signing_cert_path, 'rb') as f:
        cert_pem = f.read()
    x509 = crypto.load_certificate(crypto.FILETYPE_PEM, cert_pem)

    # Load XBRL instance
    tree = etree.parse(instance_xml_path)
    root = tree.getroot()

    # Create signature element
    ns = {
        'ds': 'http://www.w3.org/2000/09/xmldsig#',
        'xbrli': 'http://www.xbrl.org/2003/instance',
    }
    ds_ns = 'http://www.w3.org/2000/09/xmldsig#'

    sig_elem = etree.SubElement(root, f'{{{ds_ns}}}Signature')
    sig_elem.set('Id', 'xmldsig-emiten')

    # SignedInfo
    signed_info = etree.SubElement(sig_elem, f'{{{ds_ns}}}SignedInfo')
    c14n = etree.SubElement(signed_info, f'{{{ds_ns}}}CanonicalizationMethod')
    c14n.set('Algorithm', 'http://www.w3.org/TR/2001/REC-xml-c14n-20010315')

    sig_method = etree.SubElement(signed_info, f'{{{ds_ns}}}SignatureMethod')
    sig_method.set('Algorithm', 'http://www.w3.org/2001/04/xmldsig-more#rsa-sha256')

    # Reference (hash of entire document)
    reference = etree.SubElement(signed_info, f'{{{ds_ns}}}Reference')
    reference.set('URI', '')
    digest_method = etree.SubElement(reference, f'{{{ds_ns}}}DigestMethod')
    digest_method.set('Algorithm', 'http://www.w3.org/2001/04/xmlenc#sha256')

    # Compute digest
    canonicalized = etree.tostring(root, method='xml',
                                    c14n=False)  # then canonicalize
    digest = hashlib.sha256(canonicalized).digest()
    digest_value = etree.SubElement(reference, f'{{{ds_ns}}}DigestValue')
    digest_value.text = base64.b64encode(digest).decode()

    # Serialize SignedInfo and sign
    signed_info_c14n = etree.tostring(signed_info, method='xml')
    signature_value = crypto.sign(pkey, signed_info_c14n, 'sha256')
    sig_value_elem = etree.SubElement(sig_elem, f'{{{ds_ns}}}SignatureValue')
    sig_value_elem.text = base64.b64encode(signature_value).decode()

    # KeyInfo (certificate)
    key_info = etree.SubElement(sig_elem, f'{{{ds_ns}}}KeyInfo')
    x509_data = etree.SubElement(key_info, f'{{{ds_ns}}}X509Data')
    x509_cert = etree.SubElement(x509_data, f'{{{ds_ns}}}X509Certificate')
    x509_cert.text = base64.b64encode(crypto.dump_certificate(
        crypto.FILETYPE_ASN1, x509
    )).decode()

    # Save
    tree.write(output_path, xml_declaration=True, encoding='UTF-8', pretty_print=True)
    return output_path
```

---

## IDX Signature Requirements

**Note:** Indonesia (IDX) does **not** currently require digital signatures on XBRL submissions. IDXnet uses account-based authentication instead.

**Gap identified:** Unlike ESEF (EU), IDX has no requirement for XML digital signatures. This is a regulatory maturity gap — digital signatures would provide stronger legal accountability and integrity guarantees.

---

## Related

- [[ESEF]] — ESEF digital signature requirements
- [[XBRL-IDXnet-Submission]] — IDX submission security (account-based)
- [[Inline-XBRL]] — iXBRL signature placement
- [[XBRL-Pipeline-End-to-End]] — Security in the pipeline

## Sources

- [XML Digital Signature](https://www.w3.org/TR/xmldsig-core/)
- [ESEF Digital Signature Requirements](https://www.esma.europa.eu/)
- [XBRL Security](https://www.xbrl.org/usage/security-digital-signatures/)
