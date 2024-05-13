# How to Create a Minting Dapp with Molaris 

[NFTs (Non-Fungible Tokens)](https://www.google.com/url?q=https://moralis.io/non-fungible-tokens-explained-what-are-nfts/?utm_source%3Dblog%26utm_medium%3Dpost%26utm_campaign%3DNFT%252520Token%252520Development%252520%2525E2%252580%252593%252520The%252520Ultimate%252520Guide&sa=D&source=editors&ust=1711051511510227&usg=AOvVaw2qwN8DWxfNT6SIL6z2aLpU)are part of the hottest trends in Web3. However, NFT creators face the big challenge of minting or creating their work as an NFT on a blockchain.

Since NFTs are exclusive and one-of-a-kind, you must mint your digital work to make it available to sell on an NFT marketplace. Minting an NFT means publishing a single token or a collection of NFTs on a blockchain. The minting process records your NFT as a unique transaction on the Blockchain.

Let me work you through the process of creating a minting dapp using the [Moralis Web3 platform and tools](https://www.google.com/url?q=https://moralis.io/?utm_source%3Dblog%26utm_medium%3Dpost%26utm_campaign%3DHow%252520to%252520Build%252520a%252520Minting%252520Dapp&sa=D&source=editors&ust=1711051511511386&usg=AOvVaw2B0IdDDoEOD4Au_eEEMbrv). You'll learn about everything you need to create a minting dapp and how to mint your NFT with the minting Dapp.

![image](https://github.com/Toluajet/Technical-writing/blob/main/What-Are-NFTs-An-Easy-Explanation-For-Anyone.jpg)

## How Minting an NFT Works

Remember that NFTs are "Non-Fungible Tokens." Unlike Fungible tokens like Bitcoin, they are not interchangeable. That means that they are one-of-a-kind. They represent just one unique value or object; this is why they are perfect for creating digital art.

Think of an NFT as a deed to a property. The deed identifies the owner of the property – it shows the owner's name. While the Metadata represents the other information about the property like the address and blueprint of the house.

When you mint an NFT, the main thing you do is to link the token to its metadata. The token identifies the owner of the NFT, and the Metadata identifies the object and other information. Minting an NFT generally involves two steps:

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

### Calling the Mint Function

The minting function sends the transaction to the smart contract, which transmits it to the Blockchain. This minting function usually requires you to add in two variables:
1. The recipient
1. The NFT token URI

The recipient specifies the wallet address that will receive the minted NFT on the Blockchain. While the NFT token URI resolves to a[ JSON document](https://moralis.io/json-explained-what-is-json-javascript-object-notation/) that contains the NFT metadata.

As mentioned earlier, an NFT's Metadata contains all the necessary information/attributes about the NFT, like the description and name.

## How Can You mint an NFT to Blockchain?

There are two ways you can handle uploading your data to Blockchain – centralized or decentralized.

The centralized way involves uploading your NFT into a centralized server that transmits your data to the Blockchain. While this may be easier, the problem is that your data is susceptible to a "single point of failure." You can lose your data in case of an attack on the server.

On the other hand, the decentralized way involves using a minting dapp to upload your NFT to a decentralized server – [IPFS ( The InterPlanetary File System)](https://www.google.com/url?q=https://moralis.io/what-is-ipfs-interplanetary-file-system/?utm_source%3Dblog%26utm_medium%3Dpost%26utm_campaign%3DNFT%252520Token%252520Development%252520%2525E2%252580%252593%252520The%252520Ultimate%252520Guide&sa=D&source=editors&ust=1711051511515995&usg=AOvVaw1qCM-9VllyGZ0Ondqaueci). The IPFS is a distributed (decentralized) system for storing and accessing files, apps, data, and websites.

However, dealing directly with IPFS can be cumbersome and stressful. Fortunately, Moralis has seamless integration with IFPS. So, with the Moralis Web3 development tools, you can easily access the IPFS. Therefore, you can upload to the IFPS server in no time.

A major shortcut to uploading your NFT is by using a minting dapp. Creating a minting dapp effectively reduces the steps you need to create your NFTs.

## What is a Minting DApp? 

A minting dapp is a simple UI (User Interface)/application that can upload your digital assets to create an NFT on a blockchain. Minting dapps operate automatically and transmit your information to the Blockchain through smart contracts.
