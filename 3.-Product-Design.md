## Overview

### What are Captures

![Numbers Capture](https://gateway.pinata.cloud/ipfs/QmRSafQgHKJRzHbFKNDg4bsYEfKnwdLBToTCAGX3GS1Jqh)

Today photos are just raw images or videos. Empty with no information. Images and videos created with Numbers Protocol, which we coin as `Captures` , are multi-layer containers with embedded ownership, context, photo provenance, creator signature, and on-chain records to keep images and videos traceable, verifiable and unique. 

When Captures are shared and downloaded over the web, the information remains with the asset. Additionally, as a native content protocol, Numbers makes it possible for the digital creations themselves, not tokens, to truly be owned.

### Network tools

![Network overview](https://gateway.pinata.cloud/ipfs/QmS6uRyu2vsGjAF4fE4myg4bgcSPKYjyPDFdnbybUDQA87)

After Captures are defined, we are able to create a suite of tools and services to allow users to register and retrieve assets in the network. These include Capture App, Seal API, and Trace Site. By leveraging traditional cryptography approaches along with blockchain technology, we hope to provide a way to create traceable records at the beginning of the content lifecycle and help users claim copyright of their content.


#### Capture App

Capture App is the world’s first blockchain camera built for Web3.0, the first NFT camera, and also the first wallet for photo assets. 
With Capture App, users can establish ownership and context at the moment of creation. The information is sealed on the blockchain and users can access ecosystem applications from the App without the reliance on third-party platforms. It is available in [Google Play](https://play.google.com/store/apps/details?id=io.numbersprotocol.capturelite&hl=en_US&gl=US) and [App Store](https://apps.apple.com/us/app/capture-only-true-photos/id1536388009) for downloads.


#### Seal API 

Seal API provides developer tools to help advanced users to use Numbers Protocol easily to create, register and retrieve assets in the network. It has a rich API set with a friendly interface for developers to create ecosystem applications.

#### Trace Site

Trace is a website for reading photo injection and on-chain history.
It provides a basic chronicle view of photos so that readers can easily access the birth information of photos such as who and when it was created. 
For images and videos with proper creator signatures, Trace Site also helps users claim copyright of photos they create.

### Native applications

Protocols and tools are only effective if used, therefore, Numbers Protocol has built native applications to help establish the foundations of the ecosystem and allow users to experience the next-generation photo network. We expect the photo network can grow into areas such as news, social media, and gaming in the future with contributions from the developer community leveraging our tools and applications.

#### NFT Search Engine

NFT search engine is a native application of Numbers Protocol. Users can upload an NFT image or a video and view its history. This includes when it was first sold, how many tokens were minted, etc. This helps users verify whether the NFTs sold in the marketplace is the real one, and can also help users check if the NFTs they own are truly unique.

The beta site of NFT Search Engine is open for testing: [https://nftsearch.site/](https://nftsearch.site/)

#### CaptureClub

[CaptureClub](https://captureclub.cc/) is another native application of Numbers Protocol. Easy to use and it is the first NFT marketplace to feature end-to-end authenticity preservation. Users can take photos from the Capture App and list the photos to the CaptureClub marketplace with a simple click. 

By generating immutable records on the blockchain using Numbers Protocol, CaptureClub helps users verify the NFT content history and respects the copyrights of creators.

## Retrieving content and its history 

Web3.0 storage and on-chain history are key components to make content traceable and verifiable. There are four key technologies used for creating the data library of the network:

* IPFS/Filecoin for content and metadata storage. The content file and the metadata file are retrieved from here.
* Integrity blockchain for saving integrity records. The full recorded content history is retrieved from here. The current blockchain used as the integrity chain is IOTA.
* Non-fungible token for recording ownership. If any ownership transfer happens, the history can be retrieved from here. Ethereum and ThunderCore are the current supported NFT network. Binance Smart Chain and Solanoa will come later.
* Coalition for Content Provenance and Authenticity (C2PA) metadata standard for certifying the source and history of media content. This is particularly useful when the media file was not created by the network tools but other C2PA-compliant services. In that case, the provenance can be retrieved from the injections.