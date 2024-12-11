
# Requirements for Vault System

Requirements must clearly and completely encompass the full range of the user experience, with examples of key workflows from beginning to end across at least three use cases.

## Key Workflows
1. **Vault Formation**
   - Vaults are user-configurable smart contracts ("SC") allowing users to send on-chain assets (NFTs, FTs) to the SC. These assets are locked until specific criteria are met or the transaction is canceled. 
   - Users who establish the Vault SCs are the "Admin" users of each vault.

2. **Fractionalization**
   - A process where third-party users send assets or ADA to the SC and receive newly minted fractional tokens ("FTs") in exchange, based on the settings and criteria established by the Admin.

3. **Governance**
   - FT holders exhibit ownership functions impacting the assets held in the SCs.

### Use Cases
Key workflows should be detailed with user stories covering:
1. One NFT Asset Fractionalization
2. Multiple NFT Asset Fractionalization
3. Basket of Fungible Native Token Assets Fractionalization

---

## UI Requirements

### Vault Formation

#### Vault Creation Workflow
1. **User Interface**
   - **Homepage**: The user lands on the "Vaults Homepage."
   - **Create Vault**: The user clicks the "Create Vault" button at the top-right corner, opening the "My Vaults / Create New Vault" tab.

2. **Form Structure**
   - **Page 1: Create Vault**
     - A vertical scrolling web form with fields:
       1. Vault Name: Enter vault name.
       2. Vault Type: Dropdown select:
          - One Asset
          - Multiple Assets
       3. Asset Type: Dropdown select:
          - Non-fungible Asset (NFT)
          - Fungible Asset (FT)
       4. Asset Class: Dropdown select:
          - Crypto, Commodity, Bond, Loan, Real Estate, Art, Utility, Other.
       5. Whitelist/Blacklist: Dropdown select:
          - Whitelist (only specific policy IDs allowed).
          - Blacklist (specific policy IDs not allowed).
       6. Fractional Token ("FT") Supply: Enter total supply.
       7. FT Decimals: Dropdown to select 0–9.
       8. FT Thumbnail: Upload image.
       9. Funding Window:
          - Select time unit (minutes, hours, days) and enter value.
       10. Fractional Tokens Offered (%): Enter value (0–100).
       11. Fractional Tokens Retained (%): Auto-calculated based on inputs.
       12. Liquidity Pool: Specify percentage of proceeds.
       13. Valuation Method: Dropdown select:
           - **Fixed**: Enter valuation in ADA.
           - **Timer**: Set reserve amount; conditions for locking.
       14. Asset Contribution: Select:
           - **Private**: Admin contributes assets.
           - **Public**: Users contribute during the "Asset Contribution Window."

   - **Page 2: Governance**
     - Select governance type: DAO or Owner Managed.
     - Define governance actions, policy IDs, and termination conditions.

   - **Page 3: Select Assets**
     - Split-screen view: Wallet assets on the left, Vault assets on the right.
     - Add/remove assets to/from the vault.

   - **Page 4: Launch**
     - Display a summary of vault settings.
     - CTAs: Launch Vault, Save for Later, Delete.

[Create, Contribute, Invest Flow Diagram](https://docs.google.com/drawings/d/1iSaIp7J2HKekSiTn0bTZ8UtPOKUyCm1246vepzib7Uk/edit?usp=sharing)

---

### Fractionalization

#### User Contribution Workflow
1. **Landing Page**
   - Display vaults in the "Asset Window" phase.
   - Filter options:
     - Vault Valuation (Min/Max ADA)
     - Vault Status: Draft, Asset Window Open, Funding Window Open, Funded, Closed.
     - Vault Type: Single asset or multi-asset.
     - Asset Type: NFT, Fungible Token.
     - Policy ID.

2. **Investment Page**
   - Display details:
     - Funding window remaining.
     - Total FT supply.
     - Percentage of tokens offered.
     - Tokens remaining for purchase.
   - Input investment amount in ADA and calculate FT awards.

[Create, Contribute, Invest Flow Diagram](https://docs.google.com/drawings/d/1iSaIp7J2HKekSiTn0bTZ8UtPOKUyCm1246vepzib7Uk/edit?usp=sharing)

---

### Governance

#### User Governance Workflow
1. **Govern Tab**
   - View vaults filtered by association with the wallet.
   - Vault categories: Locked, Contributed, Invested, Archived.

2. **Proposals**
   - Live proposals appear with:
     - Effects
     - Time remaining
     - Vote option.

3. **Submit New Proposal**
   - Proposal types:
     - Distribute rewards.
     - Liquidate assets.
     - Stake assets.

4. **Voting Process**
   - Users vote based on FT holdings.
   - Results are displayed, and CTAs update post-vote.

5. **Governance Effects**
   - Liquidated vault proceeds are distributed pro-rata to FT holders.

[Governance Flow Diagram](https://docs.google.com/drawings/d/1tvqd4Bjoflyta9kY-iBNYNiV1uYO7jSYuEAiUuthvxs/edit?usp=sharing)