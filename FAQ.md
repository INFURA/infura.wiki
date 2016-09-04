============================
 Frequently Asked Questions
============================

.. contents::
   :depth: 4

Q. How do I sign and send a transaction with INFURA? 
=================

INFURA doesn't store accounts and therefore you can't use INFURA to sign a transaction. Instead, use INFURA to get the nonce and to do gas calculation. You will then have to use your own Middleware to handle actual signing as that will require your private key. Finally, submit the raw tx to INFURA and ask for it's receipt to show details. More details and examples can be found here: [https://github.com/MetaMask/provider-engine](https://github.com/MetaMask/provider-engine)


Q. Does INFURA support all RPC methods?   
=================

There are no local accounts in INFURA, therefore the following methods are disabled:  

`eth_coinbase`  
`eth_accounts`  
`eth_sign`  
`eth_sendTransaction`  

