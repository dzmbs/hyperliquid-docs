> For the complete documentation index, see [llms.txt](https://hyperliquid.gitbook.io/hyperliquid-docs/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/core-endpoint.md). Agents can also search and read this documentation through its [MCP server](https://hyperliquid.gitbook.io/hyperliquid-docs/~gitbook/mcp).

# Core endpoint

NOTE: Currently testnet-only.

`/core` is the next version of the HyperCore write endpoint. It supports user-configurable post-quantum signature schemes, beginning with SLH-DSA. It also features improved clarity and consistency compared to the previous endpoint.

See <https://github.com/hyperliquid-dex/slh-auth-example> for examples.

## Signed actions

<mark style="color:green;">`POST`</mark> `https://api.hyperliquid-testnet.xyz/core`

#### Headers

| Name                                           | Type   | Description        |
| ---------------------------------------------- | ------ | ------------------ |
| Content-Type<mark style="color:red;">\*</mark> | String | "application/json" |

#### Request Body

| Key                                 | Field        | Type   | Description                                                                                                |
| ----------------------------------- | ------------ | ------ | ---------------------------------------------------------------------------------------------------------- |
| a<mark style="color:red;">\*</mark> | action       | Object | The action, as on `/exchange`. A multi-sig action is not accepted                                          |
| k<mark style="color:red;">\*</mark> | userKind     | String | "m" (master), "s" (sub-account) or "v" (vault): the kind of user that the action acts for, see Users below |
| u<mark style="color:red;">\*</mark> | user         | String | The address of the user that the action acts for                                                           |
| n<mark style="color:red;">\*</mark> | nonce        | Number | The nonce. Recommended to use the current timestamp in milliseconds                                        |
| e                                   | expiresAfter | Number | Timestamp in milliseconds after which the action is rejected. Every action accepts it                      |
| A<mark style="color:red;">\*</mark> | auth         | Object | The signer and its signatures, see Authentication below                                                    |

{% tabs %}
{% tab title="200: OK Successful Response" %}

```json
{'status': 'ok', 'response': {'type': 'default'}}
```

{% endtab %}
{% endtabs %}

### Users

* Master (`"m"`): `user` is the address of a user. The action is signed by that user or by one of its API wallets.
* Sub-account (`"s"`): `user` is the address of a sub-account. The action is signed by the master account of the sub-account or by one of its API wallets.
* Vault (`"v"`): `user` is the address of a vault. The action is signed by the leader of the vault or by one of its API wallets.

An action that a sub-account or a vault cannot perform is rejected for that kind of user, and so is an action that must be signed by the user itself, such as `sendAsset`, when an API wallet signs it. The errors name what is wrong:

* `Signer <signer> cannot act for <address>`, for a master user that is not the signer or the user of the API wallet that signs.
* `Sub-account <address> is not registered to <user>.` and `Sub-account may not perform this action.`
* `Vault not registered: <address>`, `User must be the vault leader to perform action: <user> <address>` and `Vault may not perform this action.`

A multi-sig user cannot be acted for through `/core` yet, except by its API wallets: see Multi-sig on /core below.

### Authentication

`auth` is `{"1": {...}}`. The key is the type of the authentication, and its value has these fields:

| Key                                 | Field          | Type   | Description                                                                                                                                       |
| ----------------------------------- | -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| S<mark style="color:red;">\*</mark> | signer         | String | The address that signs the action                                                                                                                 |
| e<mark style="color:red;">\*</mark> | ecdsaSignature | Object | {"r": String, "s": String, "v": Number}: the secp256k1 signature of the `signer`, with `r` and `s` as 0x-prefixed hexadecimal and `v` 27 or 28    |
| s                                   | slhAuth        | Object | {"p": String, "s": String}: the signature of the SLH-DSA key of the `signer`. Required if the `signer` has a key, null or left out if it has none |

The fields of `slhAuth`:

| Key                                 | Field        | Type   | Description                            |
| ----------------------------------- | ------------ | ------ | -------------------------------------- |
| p<mark style="color:red;">\*</mark> | slhPubKey    | String | The SLH-DSA public key of the `signer` |
| s<mark style="color:red;">\*</mark> | slhSignature | String | The signature of that key              |

* The `ecdsaSignature` must be in its canonical form: its `s` at most half the order of the curve.
* A signed action whose ECDSA signature recovers to another address than the `signer` is rejected with `ECDSA signature is from <address>, not from the signer <signer>`.
* A signed action whose `slhAuth` is missing, present when the `signer` has no key, or of another key is rejected with `SLH public key does not match the one set for the signer`. A signed action whose SLH-DSA signature does not verify, or whose ECDSA signature is not canonical, is rejected with `Unable to recover signer.`

### What is signed

Both keys sign the payload: the MessagePack encoding of a map with these keys, in this order.

| Key | Field        | Value                                               |
| --- | ------------ | --------------------------------------------------- |
| c   | chain        | `"Testnet"`                                         |
| k   | userKind     | As in the signed action                             |
| u   | user         | As in the signed action                             |
| a   | action       | As in the signed action, encoded as described below |
| n   | nonce        | As in the signed action                             |
| e   | expiresAfter | As in the signed action, left out if it has none    |

* The ECDSA key signs the keccak256 hash of the byte `0x19`, the 11 ASCII bytes `Hyperliquid` and the payload. The hash is signed directly, as a raw secp256k1 signature.
* The SLH-DSA key signs the payload itself, with the parameter set SLH-DSA-SHA2-128s, the pure interface of FIPS 205 and the context string `Hyperliquid`.
* Every map has ordered string keys.
* In the `slh` field of a `setAuthState` action, `slhPubKey` is a 0x-prefixed hexadecimal string and `slhSignature` is MessagePack binary (`bin 16`) of its 7,856 bytes, not base64.
* The `data` of a `sendToEvmWithData` action is MessagePack binary of its bytes, not their hexadecimal string.
* For actions that are signed as EIP-712 typed data on `/exchange`, such as `sendAsset`, the fields after `type` are `signatureChainId`, then `hyperliquidChain`, then the remaining fields of the action's EIP-712 type in the order of that type. Their own nonce field (`nonce` or `time`) must equal the `nonce` of the signed action, or it is rejected with `Nonce mismatch.` Their `signatureChainId` and `hyperliquidChain` are not used, and any value is accepted.

## SLH-DSA keys

An address can set an SLH-DSA public key in addition to its ECDSA key. SLH-DSA is a post-quantum signature scheme, standardized in FIPS 205. Once an address has a key, every action that the address signs must be sent to `/core` and carry a signature of that key in `slhAuth`, including the actions that replace or clear the key.

* The parameter set is SLH-DSA-SHA2-128s, signed with the pure interface of FIPS 205 and the context string `Hyperliquid` (11 ASCII bytes).
* A key belongs to the address that signs. An API wallet signs with its own address, so the key of the account that it trades for does not apply to it.
* Replacing or clearing a key requires a signature of the current key. If its secret key is lost, the address can no longer sign actions.
* CoreWriter and HyperEVM do not support SLH-DSA yet.
* The `userAuthState` info request returns the key that is set for an address.

## Set an SLH-DSA key

<mark style="color:green;">`POST`</mark> `https://api.hyperliquid-testnet.xyz/core`

Sets, replaces or clears the SLH-DSA public key of the address that signs the action.

The new key signs the 22-byte message `0x01`, `0x02` (testnet), followed by the 20-byte address that signs the action. It applies from the next block.

#### Headers

| Name                                           | Type   | Description        |
| ---------------------------------------------- | ------ | ------------------ |
| Content-Type<mark style="color:red;">\*</mark> | String | "application/json" |

#### Request Body

| Key                                 | Field        | Type   | Description                                                                                                                                                                                                                                 |
| ----------------------------------- | ------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| a<mark style="color:red;">\*</mark> | action       | Object | <p>{</p><p>  "type": "setAuthState",</p><p>  "slh": {"p": String, "s": String} or null</p><p>}</p><p><br>null clears the key. Otherwise p is slhPubKey, the new public key, and s is slhSignature, its signature of the 22-byte message</p> |
| k<mark style="color:red;">\*</mark> | userKind     | String | "m"                                                                                                                                                                                                                                         |
| u<mark style="color:red;">\*</mark> | user         | String | The address that signs                                                                                                                                                                                                                      |
| n<mark style="color:red;">\*</mark> | nonce        | Number | Recommended to use the current timestamp in milliseconds                                                                                                                                                                                    |
| e                                   | expiresAfter | Number | Timestamp in milliseconds, optional                                                                                                                                                                                                         |
| A<mark style="color:red;">\*</mark> | auth         | Object | `slhAuth` is required if the address already has a key, signed by that key                                                                                                                                                                  |

{% tabs %}
{% tab title="200: OK Successful Response" %}

```json
{'status': 'ok', 'response': {'type': 'default'}}
```

{% endtab %}
{% endtabs %}

The SLH-DSA public key is 32 bytes as 0x-prefixed hexadecimal (66 characters), and the signature 7,856 bytes as standard base64 with `=` padding (10,476 characters), both in `slhAuth` and in the `slh` field of the action.

### Examples

The ECDSA private key is 32 bytes of `0x01`, whose address is `0x1a642f0e3c3af545e7acbd38b07251b3990914f1`. The SLH-DSA key is derived with the key generation of FIPS 205 from these seeds:

```
SK.seed = 0x01010101010101010101010101010101
SK.prf  = 0x54545454545454545454545454545454
PK.seed = 0xabababababababababababababababab
public key (PK.seed || PK.root) = 0xababababababababababababababababf89bfa2d25c5c02743b2f3e91557bde6
secret key (SK.seed || SK.prf || PK.seed || PK.root) = 0x0101010101010101010101010101010154545454545454545454545454545454ababababababababababababababababf89bfa2d25c5c02743b2f3e91557bde6
```

The signatures below are made with the deterministic variant of SLH-DSA signing (the randomness `opt_rand` set to `PK.seed`), and the ECDSA signatures with the deterministic nonces of RFC 6979. The ECDSA digest is the keccak256 hash that the ECDSA key signs. Each SLH-DSA signature is identified by the keccak256 hash of its 7,856 bytes, and shown as `<signature>` or `<key signature>` in the signed actions.

Setting the key, when the address has no key yet:

```
key message              = 0x01021a642f0e3c3af545e7acbd38b07251b3990914f1
keccak256(key signature) = 0x60ffd59f4e3e525e6ba4b7f9a3a283861a10dba721563243f7070cedd4076c08
payload                  = 0x85a163a7546573746e6574a16ba16da175d92a307831613634326630653363336166353435653761636264333862303732353162333939303931346631a16182a474797065ac736574417574685374617465a3736c6882a170d942307861626162616261626162616261626162616261626162616261626162616261626638396266613264323563356330323734336232663365393135353762646536a173c51eb0<the 7,856 bytes of the key signature>a16ecf0000019b76daa800
ECDSA digest             = 0xdcee40d326890338ece238633715daaddd42b7fe4d7c383177752be764276713
signed action = {"a":{"type":"setAuthState","slh":{"p":"0xababababababababababababababababf89bfa2d25c5c02743b2f3e91557bde6","s":"<key signature>"}},"k":"m","u":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","n":1767225600000,"A":{"1":{"S":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","e":{"r":"0x40e2f087616d6655065982383eac0cb5c98648ca6ff6f23a970e32c93f2075a","s":"0x3bdfc4325adb5877efe90f85c9fd844bc514d1e4c9124980ddca5c073a88294a","v":27},"s":null}}}
```

A `noop` action with `expiresAfter`, from the address with the key:

```
payload                  = 0x86a163a7546573746e6574a16ba16da175d92a307831613634326630653363336166353435653761636264333862303732353162333939303931346631a16181a474797065a46e6f6f70a16ecf0000019b76daa801a165cf0000019b76db9260
ECDSA digest             = 0xb59803549e8002d56962060bb977c1d5a1088ae5d914cbd0a84df8aac9a83315
keccak256(signature)     = 0xc59d675640210cae2ff1917f1f401dec0827a714fac1dfad47cf03ac231c01c9
signed action = {"a":{"type":"noop"},"k":"m","u":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","n":1767225600001,"e":1767225660000,"A":{"1":{"S":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","e":{"r":"0xf5319b23e7f431b18fd3a9f662a76712400dedcd8a2fa1737e5d7f5410c48990","s":"0x1e7672e00cc046cb7096e2e9b890488239922dfa82933c06fc2e5097609d9a18","v":28},"s":{"p":"0xababababababababababababababababf89bfa2d25c5c02743b2f3e91557bde6","s":"<signature>"}}}}
```

A `sendAsset` action, from the address with the key:

```
payload                  = 0x85a163a7546573746e6574a16ba16da175d92a307831613634326630653363336166353435653761636264333862303732353162333939303931346631a1618aa474797065a973656e644173736574b07369676e6174757265436861696e4964a730783636656565b068797065726c6971756964436861696ea7546573746e6574ab64657374696e6174696f6ed92a307830303030303030303030303030303030303030303030303030303030303030303030303030303032a9736f75726365446578a0ae64657374696e6174696f6e446578a0a5746f6b656ed927555344433a30786562363265656533363835666334633433393932666562636439653735343433a6616d6f756e74a3312e35ae66726f6d5375624163636f756e74a0a56e6f6e6365cf0000019b76daa802a16ecf0000019b76daa802
ECDSA digest             = 0x294ead4817535d7bf9238ad9dd69bd013e46d5a1caec371ded2e3bb62de75035
keccak256(signature)     = 0x2a98dbab1d79e9f09235308f1d582407bb11489e033e2e599a28992cc18838fb
signed action = {"a":{"type":"sendAsset","signatureChainId":"0x66eee","hyperliquidChain":"Testnet","destination":"0x0000000000000000000000000000000000000002","sourceDex":"","destinationDex":"","token":"USDC:0xeb62eee3685fc4c43992febcd9e75443","amount":"1.5","fromSubAccount":"","nonce":1767225600002},"k":"m","u":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","n":1767225600002,"A":{"1":{"S":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","e":{"r":"0x93e290c355d6c95fc50d7316d0fe4176672ba9f68be4e60e851101ae6fd27e0","s":"0x12a65900bfa917d8ad148d622885dde049d97a624492b2ee4ff5cb6756fb083a","v":27},"s":{"p":"0xababababababababababababababababf89bfa2d25c5c02743b2f3e91557bde6","s":"<signature>"}}}}
```

An order, from `0x5050a4f4b3f9338c3472dcc01a87c76a144b3c9c`, whose ECDSA private key is 32 bytes of `0x02` and which has no SLH-DSA key:

```
payload                  = 0x85a163a7546573746e6574a16ba16da175d92a307835303530613466346233663933333863333437326463633031613837633736613134346233633963a16183a474797065a56f72646572a66f72646572739186a16100a162c3a170a431303030a173a3302e31a172c2a17481a56c696d697481a3746966a3477463a867726f7570696e67a26e61a16ecf0000019b76daa803
ECDSA digest             = 0xdee3f6ab8302a5fcfad2f78cbd0639ab969bfee90b21cdfc0d7375b75f3ae704
signed action = {"a":{"type":"order","orders":[{"a":0,"b":true,"p":"1000","s":"0.1","r":false,"t":{"limit":{"tif":"Gtc"}}}],"grouping":"na"},"k":"m","u":"0x5050a4f4b3f9338c3472dcc01a87c76a144b3c9c","n":1767225600003,"A":{"1":{"S":"0x5050a4f4b3f9338c3472dcc01a87c76a144b3c9c","e":{"r":"0xe1eba308890ffe99916c01341f0769517ace3ae1d40be3253a42e818a807f1a6","s":"0x1af41428f98b42c75d0edbdd41735e6277a4ac0bd230f7e9b503b3473ba17636","v":27},"s":null}}}
```

Clearing the key, signed by the key:

```
payload                  = 0x85a163a7546573746e6574a16ba16da175d92a307831613634326630653363336166353435653761636264333862303732353162333939303931346631a16182a474797065ac736574417574685374617465a3736c68c0a16ecf0000019b76daa804
ECDSA digest             = 0xe34e33a27edf6624c248a6d09a149d0c1fd45bf741e446e77f52c03b8b493b9e
keccak256(signature)     = 0x5bdfed9536deda0ccdaec6599f1b289d52d9b847cd1db078a27a4b9f8dbce94a
signed action = {"a":{"type":"setAuthState","slh":null},"k":"m","u":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","n":1767225600004,"A":{"1":{"S":"0x1a642f0e3c3af545e7acbd38b07251b3990914f1","e":{"r":"0xccac3719e49ebb3b199236f60ab6905d5e62c205bcbcae1cf615f3ab5e7cf7f1","s":"0x57fed34bd24c47efc11ba922b0f5683fbbf11363de0835df54d316c7cc46638","v":27},"s":{"p":"0xababababababababababababababababf89bfa2d25c5c02743b2f3e91557bde6","s":"<signature>"}}}}
```

## Multi-sig on /core (implementation pending feedback)

This is how multi-sig actions are planned to work on `/core`. Until then, they are sent to `/exchange` as before.

A multi-sig action is an ordinary `/core` signed action whose `auth` has the type `multiSigV1` and holds `signers`, with the `signer`, `ecdsaSignature` and `slhAuth` of each signer of the multi-sig user:

```
{
  "a": {"type": "order", ...},
  "k": "m",
  "u": <multi-sig user>,
  "n": Number,
  "e": Number (optional),
  "A": {
    "multiSigV1": {
      "S": [   // signers
        {"S": String, "e": {"r": String, "s": String, "v": Number}, "s": Object or null},
        ...
      ]
    }
  }
}
```

* `action` is the action itself, not a `multiSig` action that wraps it, and `user` is the multi-sig user, or a sub-account or vault of it.
* Each signer signs the payload as described in What is signed, with one more field at the end of the map: `multiSigUser` (key `m`), the address of the multi-sig user whose nonce is used. A signer with an SLH-DSA key also signs with it, in its `slhAuth`.
* There is no outer signer: anyone can send the signed action once it holds enough signatures.
* Every signer must be an authorized user of the multi-sig user, appear once, and the signers must reach the threshold.
* It counts as many requests toward rate limits as it has signers, plus 8 for each SLH-DSA signature.
* An API wallet of the multi-sig user still acts for it alone, with an `auth` of the type `1`.

Compared with the `multiSig` action of `/exchange`, this drops the `multiSig` wrapper with its `signatureChainId` and `payload`, the `outerSigner` field that each signer signs, the outer signature, and the EIP-712 types that signers of user-signed actions sign.
