## Formal HoneyBadger BFT Consensus protocol description
[https://eprint.iacr.org/2016/199.pdf]()
## HoneyBadger Consensus scheme
HoneyBadger is responsible for decrypting the shares and generate a valid message (transaction receipts) that will be accepted by all. Honey Badger gets the txes as input, encrypt it and send it to Common Subset. Common Subset generates more encrypted shares (one share for each validator) and returns them to Honey Badger. These encrypted shares are decrypted by Honey Badger. Note that the encrypted share came from tx receipt so it could be different for other validators. So for each encrypted share Honey Badger needs the decryption from other validators as well. So if the number of validators is N then N decryption for each encryted share and combining them (*interpolation) we get the full decrypted share for the corresponding encrypted share. Note that No one delivers their encrypted share, it is like a private key. And a node has its own encrypted share only, to get more encrypted shares (one for each validator) it depends on Common Subset to get them correctly.

![](https://codaio.imgix.net/docs/YRwZeTeTkY/blobs/bl-NYfB7X4PFr/4556e7265575bb9417587c6a4a7b28b7d510a684fc536e965fdc7830e47b216311b393aebe3f1ac9df194b039e6869d50f693ac840808a21ef9b09df7d579d948cc8fe0e3e2b1ffce77b1dbb3c7949c52ba15b36fdc0e0525b037130d4069e916c1454d7?auto=format%2Ccompress&fit=max)
Investigate: 
*interpolation: Honey Badger uses some kind of interpolation to combine all decryption and generate a full decrypted share. This needs be thoroughly understood.
## Common Subset
This protocol generates an encrypted share for each validator and sends to HoneyBadger. To get that we need to communicate with other validators. Remember validator will not simply send their encrypted share. The reason could be trust issue or this share are meant to keep private. This protocol establishes a proper communication among validators with two sub-protocols: Reliable Broadcast and Binary Agreement
### Reliable Broadcast
There are N instance of Reliable Broadcast (one for each validator). The purpose of this protocol is to process the shares from valdiators. An instance (let say instance 'i') will receive and process the messages related to the share of validator 'i'. If the current node is validator 'x', then the instance 'x' will receive the encrypted share from Common Subset and other instances will receive nothing from Common Subset.

The messaging is done in several steps: ValMessage, EchoMessage, ReadyMessage.

How ValMessage is created?
Pieces of codewords are created for each validator from the encrypted share via ErasureCoding. The codewords are used as leaves to build [Merkle Tree](https://en.wikipedia.org/wiki/Merkle_tree) and ValMessages for validators. ValMessage sent to a validator consists of Merkle Root, codeword for that validator and Merkle Proof by which one can verify that the codeword is used as a leaf and the Merkle Root is valid. So ValMessage sent to valdiators are different, only Merkle Root is same.

EchoMessage is simply confirmation of ValMessage. When an instance 'i' receives a ValMessage from validator 'i', it constructs EchoMessage, copying the values of ValMessage, and delivers to everyone. Note that after receiving all EchoMessage, one can combine them and restore the whole Merkle Tree and all the codewords. So if every one is honest, then the process of sending ValMessage and EchoMessage is equivalent to sending the whole Merkle Tree and all codewords to everyone else. But we have to assume there could be dishonest validators, so instead of sending the whole thing, we are distributing the data to everyone else and they are confirming via EchoMessage.

So after enough EchoMessage is received, an instance 'i' can decode via ErasureCoding combining received EchoMessage and sends ReadyMessage which confirms that 'I just got all necessary info for validator i and decoded them properly'. It consists of only the Merkle Root. After receiving enough ReadyMessage, encrypted share is generated from EchoMessage and ReadyMessage and returned to Common Subset. The same process is happening in all instances. 

![](https://codaio.imgix.net/docs/YRwZeTeTkY/blobs/bl-Z3BLiiaIJq/3ad353932a36320cc9305d1cfbe5dcff3ee79ac3ddbf758916165ee67a5be8c0bbb4f3587ea49b09c8df91e74357e17f49668a5fde0e9b7d7600e2b5a340b1c0b53b82d988b25ac6b201ff428db67c78927c68e219084b0bd82939f75267fcc02e40fcf9?auto=format%2Ccompress&fit=max)
### Binary Agreement
![](https://codaio.imgix.net/docs/YRwZeTeTkY/blobs/bl-Faw83moAZ9/1d5be0dade94e2a20f2f4a8e314b76dd610d8e11dba916584e24a1de7dd85b44ec2751c2fc741fa3a07fca5835c8b9f4442ac6c5913510ffcf7c72bdd75d4c2b705677a4df2d15cceaf2c565dca38f281f62dfb99db93fbd8e16eb2e983df35b74f7f892?auto=format%2Ccompress&fit=max)
#### Common Coin
![](https://codaio.imgix.net/docs/YRwZeTeTkY/blobs/bl-MsDml-lndh/9d4c8aec16b5f726153dea2d958791521dce50a7141f2809d6464f561d07ad113109fcb3b1bd5bac800173389766eae4561cbab4333214acc5e6420e9a83d85bb041e6b877caa23ccaa0e47f9f8c16bebb874a5eed79a9696baa0cf9e7a38bf2e1757816?auto=format%2Ccompress&fit=max)
#### Binary Broadcast