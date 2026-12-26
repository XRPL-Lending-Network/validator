# Amendment voting policy

XRPL Lending Network has operated a validator on XRP Ledger Mainnet since August 2026. This policy explains how we decide which amendments to support on Mainnet.

**Domain** · [xrpl-lending.network](https://xrpl-lending.network)  
**Validator master public key** · `nHBbb5bAsVZYvHN36BGGF7bntYNJ2E2pDw4evUS23u1n6SzgHsJt`  
**Public records** · [Validator and amendment positions](https://xrpscan.com/validator/nHBbb5bAsVZYvHN36BGGF7bntYNJ2E2pDw4evUS23u1n6SzgHsJt) · [Node operations](https://xrpl-lending.network/docs/for-developers/node-operations)  
**Contact** · [info@xrpl-lending.network](mailto:info@xrpl-lending.network)

## Voting policy

We review each amendment’s specification, implementation and relevant tests before voting **Yes**. We vote **No** while the review is incomplete or a material concern remains open. Security and correctness fixes take priority. For bundled amendments, our decision covers every change in the package.

### Voting independence

We make voting decisions independently of amendment authors, validator list publishers and other operators. We consider their technical findings alongside our own. The number of votes an amendment has received does not determine our position.

We may withdraw support at any point before activation if new findings materially change our assessment of security or correctness. We record the date and grounds for each change in position.

### Commercial interests

XRPL Lending Network develops credit infrastructure and operates Network Broker. We have a direct commercial interest in the adoption of native lending on the XRP Ledger. The security and integrity of the ledger take precedence over our product roadmap.

## Mainnet voting positions

The table records XRPL Lending Network’s decisions on [open amendments](https://xrpscan.com/amendments) as of **27 December 2026**. [XRPScan](https://xrpscan.com/validator/nHBbb5bAsVZYvHN36BGGF7bntYNJ2E2pDw4evUS23u1n6SzgHsJt) shows the latest votes reported for our validator.

| Amendment | Our position | Basis |
|---|:---:|---|
| [`fixCleanup3_5_0`](#fixcleanup3_5_0) | **Yes** | Transaction validation and asset accounting fixes |
| [`ConfidentialTransfer`](#confidentialtransfer) | **No** | Proof verification cost for validators |
| [`SingleAssetVault`](#singleassetvault) | **No** | Share rounding and withdrawal fees |
| [`LendingProtocol`](#lendingprotocol) | **No** | Debt, first-loss cover and default accounting |
| [`LendingProtocolV1_1`](#lendingprotocolv1_1) | **No** | Interest recognition and closed-ended vaults |
| [`DynamicMPT`](#dynamicmpt) | **No** | Enforcing permanent restrictions on issuer changes |
| [`Sponsor`](#sponsor) | **No** | Reserve coverage when sponsorship ends or transfers |

## Decision rationale

### fixCleanup3_5_0

We support the [3.5.0 fixes](https://xrpl.org/blog/2026/xrpld-3.5.0) because they close gaps in transaction validation across several parts of the ledger. The amendment rejects known-invalid public key encodings and stops processing a payment path if the sum of intermediate token amounts overflows.

Two changes are particularly relevant to asset holders. [VaultWithdraw](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html) applies the asset’s transfer fee when the holder directs funds to a third party. [Loan broker deletion](https://xls.xrpl.org/xls/XLS-0066-lending-protocol/66.6-fix-cleanup-3_5_0/index.html) checks that the owner is authorized to receive the remaining first-loss capital before returning it.

### ConfidentialTransfer

We support the goal of [XLS-96](https://xls.xrpl.org/xls/XLS-0096-confidential-mpt.html): it lets businesses settle MPT payments without publicly disclosing individual transfer amounts or confidential balances. Our review of xrpld 3.5.0 found that the supply accounting works as specified. The ledger tracks the confidential portion of the supply within the total outstanding amount, and aggregate supply remains publicly verifiable.

Our open concern is performance. Verifying the proof of one confidential transfer takes validators far longer than verifying an ordinary signature, while the transaction costs ten times the base fee. A [faster verifier](https://github.com/XRPLF/mpt-crypto/pull/104) has been merged in the cryptographic library but is not part of xrpld 3.5.0. We will reassess our position when an xrpld release includes it.

### Native lending

We support native lending on the XRP Ledger. We are reviewing all three amendments and awaiting further updates to the implementation. We will reassess each amendment separately as those updates become available.

#### SingleAssetVault

Our [XLS-65](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html) review focuses on how many shares a vault burns for small or repeated withdrawals. When a holder sends assets to another account, the shares redeemed must cover the applicable transfer fee so that other depositors do not bear that cost.

#### LendingProtocol

Under [XLS-66](https://xls.xrpl.org/xls/XLS-0066-lending-protocol.html), an impaired loan may already have reduced the value of vault shares before default. Our review covers loans that default after partial repayment. The reduction in broker debt must reconcile with the first-loss capital applied and the loss the vault absorbs. The same loss must never reduce share value twice.

#### LendingProtocolV1_1

Under [XLS-65.4](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault/65.4-lending-protocol-v1_1/index.html), new vaults recognize interest when borrowers pay it. We are reviewing whether existing vaults retain their accounting rules and whether closed-ended vaults accept deposits and redemptions only during the permitted periods.

### DynamicMPT

Under [XLS-94](https://xls.xrpl.org/xls/XLS-0094-dynamic-MPT.html), issuers can permanently lock individual token properties. Our review focuses on whether a locked transfer fee stays fixed through subsequent metadata and capability changes, and how a vault accounts for permitted fee changes on withdrawal.

### Sponsor

The [reserve-accounting fix in xrpld 3.4.0](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-aug2026) restricts when a sponsor can withdraw support. Our [XLS-68](https://xls.xrpl.org/xls/XLS-0068-sponsored-fees-and-reserves.html) review focuses on failed transfers of responsibility. If the owner is even one drop short of the required reserve and no replacement sponsor takes over, the original sponsor must remain responsible while the object exists.

## Earlier Mainnet activations

These dates mark [activation on Mainnet](https://xrpscan.com/amendments). Our decision history begins on 24 December 2026.

| Enabled on Mainnet | Amendment | Relevant change |
|---|---|---|
| 11 Sep 2026 | [`fixCleanup3_3_0`](https://xrpl.org/resources/known-amendments#fixcleanup3_3_0) | Aligned freeze checks for transfers involving vault and loan broker pseudo-accounts. |
| 8 Oct 2026 | [`PermissionDelegationV1_1`](https://xrpl.org/resources/known-amendments#permissiondelegationv1_1) | Enabled accounts to delegate specific transaction permissions. |
| 9 Oct 2026 | [`BatchV1_1`](https://xrpl.org/resources/known-amendments#batchv1_1) | Introduced batch processing with corrected authorization checks. |
| 9 Oct 2026 | [`fixBatchV1_2`](https://xrpl.org/resources/known-amendments#fixbatchv1_2) | Required each inner transaction to use the `RawTransaction` wrapper. |
| 4 Nov 2026 | [`fixCleanup3_4_0`](https://xrpl.org/resources/known-amendments#fixcleanup3_4_0) | Revised vault withdrawal rounding and the handling of first-loss cover on default. |

## Change history

| Date | Record |
|---|---|
| 24 Dec 2026 | Initial validator snapshot. XRPScan showed support for `fixCleanup3_5_0` only. |
| 25 Dec 2026 | Completed our first review of `ConfidentialTransfer`. Our position remains **No** until an xrpld release includes faster proof verification. |
