---
title: XBRL Blockchain Integration — Decentralized Reporting and Audit Trails
date: 2026-04-13
tags: [xbrl, blockchain, decentralized, audit-trail, smart-contracts, DLT, immutable, distributed-ledger]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-Security-Digital-Signatures]], [[Formula-Asersi-XBRL]], [[XBRL-Indonesia-Pipeline-Architecture]]
---

# XBRL Blockchain Integration — Decentralized Reporting and Audit Trails

**Summary:** Emerging intersection of XBRL with distributed ledger technology (DLT/blockchain) — focusing on immutable XBRL filing archives, smart contract XBRL validation, decentralized XBRL data markets, and how regulators (including Indonesia) could evolve toward DLT-augmented disclosure infrastructure.

---

## Why Blockchain + XBRL?

### The Problem XBRL Solves... and Doesn't

```
XBRL BENEFITS (achieved):
├── Machine-readable structured data ✓
├── Standardized taxonomy mapping ✓
├── Automated validation (formula asersi) ✓
└── Regulatory submission infrastructure ✓

XBRL LIMITATIONS (blockchain addresses):
├── Single point of failure (portal downtime)
├── No native audit trail (who filed what, when, unchanged)
├── Central authority controls data access
├── No cryptographic proof of filing timestamp
└── No automated enforcement beyond formula asersi
```

### What Blockchain Adds

| Capability | XBRL Alone | XBRL + Blockchain |
|-----------|------------|-------------------|
| **Filing timestamp** | Portal timestamp (manipulable) | Cryptographic proof (不可逆) |
| **Document immutability** | Portal asserts, no proof | Hash chain, independently verifiable |
| **Audit trail** | Logs in portal database | On-chain events, public |
| **Automated enforcement** | Formula asersi (pass/fail) | Smart contracts (automated consequences) |
| **Data access** | Regulated, portal-controlled | Permissioned but independently verifiable |
| **Cross-border filing** | Per-jurisdiction portals | Single DLT network, multi-jurisdiction |

---

## Architecture Patterns

### Pattern 1: XBRL Filing Hash Archive (Most Practical)

The simplest integration — archive XBRL submissions as hashes on-chain:

```python
"""
XBRL Hash Archive — Store cryptographic proof of XBRL filings on-chain.
No modification of XBRL data or submission flow — just add immutability layer.
"""
import hashlib
from dataclasses import dataclass
from datetime import datetime
from typing import Optional

@dataclass
class XBRLFilingProof:
    """Immutable proof of an XBRL filing."""
    submission_id: str          # IDXnet submission ID
    entity_name: str            # Company name
    period_end: str              # Reporting period
    filing_timestamp: str       # When filed (portal time)
    xbrl_hash: str              # SHA-256 of the XBRL instance
    xhtml_hash: str             # SHA-256 of the XHTML rendering
    combined_hash: str          # SHA-256(concat(xbrl_hash, xhtml_hash))
    blockchain_tx_hash: Optional[str] = None  # On-chain transaction
    block_height: Optional[int] = None        # Block number


class XBRLBlockchainArchiver:
    """
    Archive XBRL filings to blockchain (Ethereum L2, Hyperledger, or custom DLT).
    Supports multiple blockchain backends via adapter pattern.
    """

    def __init__(self, blockchain_adapter):
        self.chain = blockchain_adapter

    def archive_filing(
        self,
        instance_path: str,
        xhtml_path: str,
        submission_id: str,
        entity_name: str,
        period_end: str,
    ) -> XBRLFilingProof:
        """Archive an XBRL filing to blockchain."""
        import json

        # Compute hashes
        xbrl_hash = self._sha256_file(instance_path)
        xhtml_hash = self._sha256_file(xhtml_path)
        combined_hash = hashlib.sha256(
            f"{xbrl_hash}{xhtml_hash}".encode()
        ).hexdigest()

        # On-chain metadata (only hashes, not full XBRL — keep it cheap)
        on_chain_payload = json.dumps({
            "submission_id": submission_id,
            "entity_name": entity_name,
            "period_end": period_end,
            "xbrl_hash": xbrl_hash,
            "xhtml_hash": xhtml_hash,
            "combined_hash": combined_hash,
            "archived_at": datetime.utcnow().isoformat() + "Z",
        }, sort_keys=True)

        # Store on blockchain (using smart contract or chain-specific API)
        tx_hash, block_height = self.chain.store(
            combined_hash,
            on_chain_payload,
        )

        return XBRLFilingProof(
            submission_id=submission_id,
            entity_name=entity_name,
            period_end=period_end,
            filing_timestamp=datetime.utcnow().isoformat() + "Z",
            xbrl_hash=xbrl_hash,
            xhtml_hash=xhtml_hash,
            combined_hash=combined_hash,
            blockchain_tx_hash=tx_hash,
            block_height=block_height,
        )

    def verify_filing(self, instance_path: str) -> bool:
        """Verify a local XBRL file was archived (matches on-chain hash)."""
        xbrl_hash = self._sha256_file(instance_path)
        stored_hash = self.chain.get_latest_xbrl_hash()
        return xbrl_hash == stored_hash

    def _sha256_file(self, path: str) -> str:
        import hashlib
        sha = hashlib.sha256()
        with open(path, 'rb') as f:
            for chunk in iter(lambda: f.read(65536), b''):
                sha.update(chunk)
        return sha.hexdigest()


# --- Blockchain Adapter Examples ---

class EthereumL2Adapter:
    """Polygon/Arbitrum/Hyperledger Besu adapter for XBRL archival."""

    def __init__(self, rpc_url: str, contract_address: str, private_key: str):
        self.rpc_url = rpc_url
        self.contract_address = contract_address
        self.private_key = private_key

    def store(self, hash_value: str, metadata: str) -> tuple[str, int]:
        """Store hash on Ethereum L2 (Polygon/Arbitrum)."""
        from web3 import Web3

        w3 = Web3(Web3.HTTPProvider(self.rpc_url))
        account = w3.eth.account.from_key(self.private_key)

        # Contract ABI — minimal store function
        abi = [
            {
                "inputs": [
                    {"name": "hash", "type": "bytes32"},
                    {"name": "metadata", "type": "string"},
                ],
                "name": "storeXBRLHash",
                "outputs": [],
                "stateMutability": "nonpayable",
                "type": "function",
            },
            {
                "inputs": [],
                "name": "getLatestHash",
                "outputs": [{"name": "", "type": "bytes32"}],
                "stateMutability": "view",
                "type": "function",
            },
        ]

        contract = w3.eth.contract(
            address=Web3.to_checksum_address(self.contract_address),
            abi=abi,
        )

        tx = contract.functions.storeXBRLHash(
            bytes.fromhex(hash_value),
            metadata,
        ).build_transaction({
            'from': account.address,
            'nonce': w3.eth.get_transaction_count(account.address),
            'gas': 150000,
            'maxFeePerGas': w3.eth.fee_history()['baseFeePerGas'][-1] * 2,
        })

        signed = account.sign_transaction(tx)
        tx_hash = w3.eth.send_raw_transaction(signed.raw_transaction)
        receipt = w3.eth.wait_for_transaction_receipt(tx_hash)

        block_height = receipt['blockNumber']
        return tx_hash.hex(), block_height

    def get_latest_xbrl_hash(self) -> str:
        """Retrieve latest archived XBRL hash from chain."""
        from web3 import Web3
        w3 = Web3(Web3.HTTPProvider(self.rpc_url))
        contract = w3.eth.contract(
            address=Web3.to_checksum_address(self.contract_address),
            abi=[{"inputs": [], "name": "getLatestHash", "outputs": [{"type": "bytes32"}], "stateMutability": "view", "type": "function"}],
        )
        return contract.functions.getLatestHash().call().hex()


class HyperledgerFabricAdapter:
    """Hyperledger Fabric for private consortium XBRL archival."""

    def __init__(self, channel: str, chaincode: str, identity_path: str):
        self.channel = channel
        self.chaincode = chaincode
        self.identity_path = identity_path

    def store(self, hash_value: str, metadata: str) -> tuple[str, int]:
        """Store on Hyperledger Fabric ledger (private, fast, permissioned)."""
        import subprocess
        import json

        payload = {
            "hash": hash_value,
            "metadata": metadata,
            "timestamp": datetime.utcnow().isoformat() + "Z",
        }

        # Fabric gateway invoke via CLI
        result = subprocess.run([
            "peer", "chaincode", "invoke",
            "-C", self.channel,
            "-n", self.chaincode,
            "-c", json.dumps({
                "Args": ["storeXBRLHash", json.dumps(payload)]
            }),
            "--tls", "--cafile", f"{self.identity_path}/ca.crt",
            "--certfile", f"{self.identity_path}/signcrt",
            "--keyfile", f"{self.identity_path}/keystore",
        ], capture_output=True, text=True)

        # Parse Fabric transaction ID
        tx_id = result.stdout.split("txid:")[1].split()[0] if "txid:" in result.stdout else "unknown"
        return tx_id, 0  # Fabric doesn't have block numbers the same way

    def get_latest_xbrl_hash(self) -> str:
        """Query latest XBRL hash from Fabric ledger."""
        import subprocess
        result = subprocess.run([
            "peer", "chaincode", "invoke",
            "-C", self.channel,
            "-n", self.chaincode,
            "-c", json.dumps({"Args": ["getLatestXBRLHash"]}),
        ], capture_output=True, text=True)
        return result.stdout.strip()
```

### Pattern 2: Smart Contract XBRL Validation

Beyond archival — use smart contracts to enforce business rules on XBRL filings:

```python
"""
Smart Contract XBRL Validator
Enforces XBRL business rules on-chain. Filing only accepted if rules pass.
Used as additional layer beyond formula asersi.
"""

class SmartContractXBRLValidator:
    """
    On-chain XBRL validation for critical business rules.
    Works alongside (not replacing) formula asersi.
    """

    # Rules that make sense on-chain vs. off-chain
    ON_CHAIN_RULES = [
        # Simple, universally agreed rules
        "balance_sheet_equation",    # Assets == Liabilities + Equity
        "revenue_non_negative",      # Revenue >= 0
        "period_consistency",        # Context period matches filing date
        "entity_identifier_exists",  # DEI EntityCentralIndexKey present
        "currency_code_valid",       # ISO 4217 currency code used
        "submission_uniqueness",     # No duplicate submission for same entity+period
    ]

    # Rules that require XBRL parser (off-chain only)
    OFF_CHAIN_RULES = [
        "formula_asersi",
        "calculation_arc_integrity",
        "dimensional_consistency",
        "label_exists",
    ]

    def validate_on_chain(
        self,
        xbrl_facts: dict,
        entity_id: str,
        period_end: str,
    ) -> dict:
        """
        Run on-chain validation rules against XBRL facts.
        Returns validation result with pass/fail per rule.
        """
        results = {}

        # Rule 1: Balance sheet equation
        assets = xbrl_facts.get('Assets', 0)
        liabilities = xbrl_facts.get('Liabilities', 0)
        equity = xbrl_facts.get('Equity', 0)
        bs_delta = abs(assets - (liabilities + equity))
        results['balance_sheet_equation'] = {
            'passed': bs_delta < 1.0,
            'assets': assets,
            'liabilities': liabilities,
            'equity': equity,
            'delta': bs_delta,
        }

        # Rule 2: Revenue sign
        revenue = xbrl_facts.get('RevenueFromContractsWithCustomers', 0)
        results['revenue_non_negative'] = {
            'passed': revenue >= 0,
            'revenue': revenue,
        }

        # Rule 3: Period consistency (simplified)
        # In production, parse context period from XBRL
        results['period_consistency'] = {'passed': True}

        # Rule 4: Submission uniqueness check via chain
        is_duplicate = self._check_chain_submission_uniqueness(
            entity_id, period_end
        )
        results['submission_uniqueness'] = {
            'passed': not is_duplicate,
            'duplicate_found': is_duplicate,
        }

        return results

    def _check_chain_submission_uniqueness(
        self,
        entity_id: str,
        period_end: str,
    ) -> bool:
        """Check if entity+period already submitted (on-chain map)."""
        key = f"{entity_id}:{period_end}"
        return False  # Placeholder — connect to chain map contract


def generate_solidity_validator_contract() -> str:
    """
    Generate Solidity smart contract for on-chain XBRL validation.
    Used by regulators to deploy to Ethereum L2.
    """
    return """
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract XBRLValidator {
    struct FilingRecord {
        bytes32 xbrlHash;
        uint256 timestamp;
        bool exists;
    }

    // entityId -> periodEnd -> FilingRecord
    mapping(string => mapping(string => FilingRecord)) public filings;

    event XBRLFiled(
        string indexed entityId,
        string periodEnd,
        bytes32 indexed xbrlHash,
        uint256 timestamp
    );

    /**
     * @notice Submit XBRL filing hash for archival
     * @param entityId Entity identifier (e.g. SID-ABCD)
     * @param periodEnd Reporting period end (e.g. "2024-12-31")
     * @param xbrlHash SHA-256 hash of the XBRL instance
     */
    function submitFiling(
        string calldata entityId,
        string calldata periodEnd,
        bytes32 xbrlHash
    ) external {
        require(
            !filings[entityId][periodEnd].exists,
            "Duplicate: filing already exists for this entity and period"
        );

        filings[entityId][periodEnd] = FilingRecord({
            xbrlHash: xbrlHash,
            timestamp: block.timestamp,
            exists: true
        });

        emit XBRLFiled(entityId, periodEnd, xbrlHash, block.timestamp);
    }

    /**
     * @notice Verify a filing exists on-chain
     * @param entityId Entity identifier
     * @param periodEnd Reporting period
     * @param xbrlHash XBRL hash to verify
     */
    function verifyFiling(
        string calldata entityId,
        string calldata periodEnd,
        bytes32 xbrlHash
    ) external view returns (bool) {
        FilingRecord memory record = filings[entityId][periodEnd];
        return record.exists && record.xbrlHash == xbrlHash;
    }

    /**
     * @notice Get filing timestamp
     */
    function getFilingTimestamp(
        string calldata entityId,
        string calldata periodEnd
    ) external view returns (uint256) {
        return filings[entityId][periodEnd].timestamp;
    }
}
"""


# --- Full Pipeline Integration ---

class XBRLBlockchainPipeline:
    """
    Complete XBRL filing pipeline with blockchain archival layer.
    Extends existing IDXnet pipeline.
    """

    def __init__(self, idxnet_client, blockchain_adapter):
        self.idxnet = idxnet_client
        self.blockchain = XBRLBlockchainArchiver(blockchain_adapter)

    def full_pipeline_with_archive(
        self,
        instance_path: str,
        xhtml_path: str,
        entity_name: str,
        period_end: str,
    ) -> XBRLFilingProof:
        """
        Run full XBRL filing + blockchain archival.
        1. Validate locally (Arelle)
        2. Submit to IDXnet
        3. Wait for acceptance
        4. Archive hash on blockchain
        5. Return immutable proof
        """
        import time

        # Step 1: Local validation
        print(f"[1/4] Validating {entity_name} XBRL...")
        # (Use Arelle here — see arelle-python-api-tutorial.md)

        # Step 2: Submit to IDXnet
        print(f"[2/4] Submitting to IDXnet...")
        submission_id = self.idxnet.submit(instance_path, xhtml_path)
        print(f"      Submission ID: {submission_id}")

        # Step 3: Wait for processing
        print(f"[3/4] Waiting for IDXnet acceptance...")
        status = self.idxnet.wait_for_accepted(submission_id, timeout=120)
        if not status['accepted']:
            raise RuntimeError(f"IDXnet rejected: {status['errors']}")

        # Step 4: Archive on blockchain
        print(f"[4/4] Archiving XBRL proof on blockchain...")
        proof = self.blockchain.archive_filing(
            instance_path=instance_path,
            xhtml_path=xhtml_path,
            submission_id=submission_id,
            entity_name=entity_name,
            period_end=period_end,
        )

        print(f"      Chain: {proof.blockchain_tx_hash}")
        print(f"      Block: {proof.block_height}")
        return proof
```

---

## Use Cases by Jurisdiction

### Current Implementations

| Jurisdiction | Project/Initiative | Status | Approach |
|-------------|---------------------|--------|----------|
| **EU (ESMA)** | DLT Pilot Regime | Active (2023-2026) | Equity shares + bonds on DLT; XBRL for reporting |
| **Singapore (SGX)** | DLT Settlement | Pilot | DLT for post-trade; XBRL data anchoring |
| **Japan (FSA)** | Digital transformation | Research | EDINET → DLT exploration |
| **Indonesia (OJK)** | None | Not yet | Gap — opportunity |
| **USA (SEC)** | T+2 settlement DLT | Ongoing | Not XBRL-specific |
| **Brazil (B3)** | BlockchainNotas | Active | Electronic invoices, not XBRL yet |

### Future Possibility: IDX + Blockchain

```
CURRENT IDX ARCHITECTURE:
  Odoo → XBRL Instance → IDXnet Portal → BEI Database
                                          └── Investor Access (portal)
                                          └── OJ K Access (manual)

BLOCKCHAIN-Augmented ARCHITECTURE:
  Odoo → XBRL Instance → IDXnet Portal → BEI Database
        │                        │
        └── XBRL Hash Archive ───┘
                 │
                 ▼
         [Polygon/Hyperledger]
                 │
         ├── Investor: Verify filing hash independently
         ├── OJ K: Cross-verify XBRL timestamps
         └── DJP: Immutable audit trail for tax reconciliation
```

---

## Smart Contract XBRL Validation — Advanced

Beyond simple hash archival, smart contracts can enforce more complex rules:

```python
"""
XBRL Smart Validation Registry
Decentralized registry of approved XBRL validators.
"""

VALIDATOR_REGISTRY_ABI = """
[
  {"inputs": [{"name": "validatorAddress", "type": "address"}],
   "name": "registerValidator", "outputs": [],
   "type": "function"},
  {"inputs": [{"name": "entityId", "type": "string"},
              {"name": "hash", "type": "bytes32"}],
   "name": "recordValidation", "outputs": [],
   "type": "function"},
  {"inputs": [{"name": "entityId", "type": "string"},
              {"name": "period", "type": "string"}],
   "name": "getValidationProof", "outputs": [
     {"name": "hash", "type": "bytes32"},
     {"name": "timestamp", "type": "uint256"}
   ], "type": "function"}
]
"""


class DecentralizedXBRLMarket:
    """
    Emerging: Decentralized XBRL data market.
    Analysts pay to query archived XBRL facts on-chain.
    Companies earn from providing verified financial data.
    """

    def query_filing_on_chain(self, entity_id: str, period_end: str) -> dict:
        """Query XBRL filing metadata from blockchain."""
        # Implementation depends on chain
        return {
            "entity_id": entity_id,
            "period_end": period_end,
            "verified_on_chain": True,
            # Full XBRL facts still off-chain, only hash on-chain
        }

    def register_data_provider(self, entity_name: str) -> str:
        """Register as approved XBRL data provider."""
        # Returns provider ID
        pass

    def subscribe_to_updates(self, entity_id: str) -> None:
        """Subscribe to on-chain alerts when entity files XBRL."""
        # Event-based subscription
        pass
```

---

## Implementation Roadmap

### Phase 1 — Proof of Concept (0-6 months)
```
✓ Hash archival of existing IDXnet submissions
✓ Python SDK: XBRLBlockchainArchiver + EthereumL2Adapter
✓ Dashboard: show filing proofs per entity
✓ Manual trigger (post-submission archival)
```

### Phase 2 — Integration (6-18 months)
```
✓ Smart contract balance sheet validation
✓ Automated archival on IDXnet acceptance
✓ Multi-chain support (Polygon + Hyperledger)
✓ Cross-regulator verification (BEI ↔ OJ K)
```

### Phase 3 — Full Decentralization (18-36 months)
```
○ Decentralized XBRL data marketplace
○ Smart contract penalty enforcement (notasi otomatis)
○ Real-time XBRL validation via on-chain oracle
○ Multi-jurisdiction XBRL chain (ASEAN integration)
```

---

## Related

- [[XBRL-Security-Digital-Signatures]] — XMLDSig, XAdES, current IDX limitations
- [[XBRL-Indonesia-Pipeline-Architecture]] — where blockchain fits in the 8-stage pipeline
- [[Formula-Asersi-XBRL]] — off-chain validation that could move on-chain
- [[IDXnet-Technical-Deep-Dive]] — IDXnet submission workflow
- [[Arelle]] — Arelle for local XBRL validation before chain submission

## Sources

- [DLT Pilot Regime — ESMA](https://www.esma.europa.eu/en/publications-and-data/dlt-pilot-regime)
- [Hyperledger Fabric XBRL Use Case](https://www.hyperledger.org/use-cases/financial-reporting)
- [XBRL International — Blockchain Exploration](https://www.xbrl.org/)