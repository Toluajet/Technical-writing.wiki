# How to Create a Minting Dapp with Molaris 

[NFTs (Non-Fungible Tokens)](https://www.google.com/url?q=https://moralis.io/non-fungible-tokens-explained-what-are-nfts/?utm_source%3Dblog%26utm_medium%3Dpost%26utm_campaign%3DNFT%252520Token%252520Development%252520%2525E2%252580%252593%252520The%252520Ultimate%252520Guide&sa=D&source=editors&ust=1711051511510227&usg=AOvVaw2qwN8DWxfNT6SIL6z2aLpU)are part of the hottest trends in Web3. However, NFT creators face the big challenge of minting or creating their work as an NFT on a blockchain.

Since NFTs are exclusive and one-of-a-kind, you must mint your digital work to make it available to sell on an NFT marketplace. Minting an NFT means publishing a single token or a collection of NFTs on a blockchain. The minting process records your NFT as a unique transaction on the Blockchain.

Let me work you through the process of creating a minting dapp using the [Moralis Web3 platform and tools](https://www.google.com/url?q=https://moralis.io/?utm_source%3Dblog%26utm_medium%3Dpost%26utm_campaign%3DHow%252520to%252520Build%252520a%252520Minting%252520Dapp&sa=D&source=editors&ust=1711051511511386&usg=AOvVaw2B0IdDDoEOD4Au_eEEMbrv). You'll learn about everything you need to create a minting dapp and how to mint your NFT with the minting Dapp.


## How Minting an NFT Works?

Remember that NFTs are "Non-Fungible Tokens." Unlike Fungible tokens like Bitcoin, they are not interchangeable. That means that they are one-of-a-kind. They represent just one unique value or object; this is why they are perfect for creating digital art.

Think of an NFT as a deed to a property. The deed identifies the owner of the property – it shows the owner's name. While the Metadata represents the other information about the property like the address and blueprint of the house.

When you mint an NFT, the main thing you do is to link the token to its metadata. The token identifies the owner of the NFT, and the Metadata identifies the object and other information.
Therefore, minting an NFT generally involves two steps:

* Publishing an NFT smart contract on the Blockchain
* Calling the minting function.

### Publishing an NFT smart contract on the Blockchain

You can use two types of token standards to publish your smart contract on the Ethereum blockchain –[ ERC-721](https://moralis.io/erc721-contract-exploring-erc721-smart-contracts/) and[ ERC-1155](https://moralis.io/erc1155-exploring-the-erc-1155-token-standard/?utm_source=blog&utm_medium=post&utm_campaign=NFT%2520Generate%2520and%2520Mint%2520%25E2%2580%2593%2520How%2520to%2520Generate%2520Non-Fungible%2520Tokens). Although you can use the two token standards, there is a slight difference you should know.

ERC-721 is a single token standard, so it can only support transferring or minting one NFT at once. On the other hand, the ERC-1155 is a multi-token standard and can support multiple transfers with batch functionality. Below is a table that show their difference 

| **ERC-721** | **ERC-1155** |
 --- | ---
| can be used for only NFTs  | allows creations of semi-fungible tokens and NFTs |
| needs a new smart contract for each token| smart contract can support an infinite number of tokens|
|doesn't support batch transfer | allows batch transfer of tokens|

Your choice of the token standard should depend on the number of NFTs you want to mint at a time and if you want batch functionality.

Regardless of your choice of the token standard to mint your NFT, Moralis web3 tools give you the infrastructure to make it easy to build your minting dapp. Furthermore, you get full support for your minting dapp