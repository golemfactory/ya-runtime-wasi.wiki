# Crypto


```typescript 
export declare namespace eth {
  /// New Random secret key, 32bytes
  export function newKey(): ArrayBuffer;

  /// hex string without 0x
  export function prvToAddress(pk: ArrayBuffer): string;

  /// hex string without 0x
  export function pubToAddress(pubK: ArrayBuffer): string;

  /// pk - 32 bytes private key, messageHash - 32 bytes message hash.
  export function sign(pk: ArrayBuffer, messageHash: ArrayBuffer): ArrayBuffer;
  /// returns 32 bytes
  export function keccak256(bytes : ArrayBuffer): ArrayBuffer;
  // 
  // messageHash - 32 message hash,
  // signarure - 32 bytes R, 32 bytes S, 1 byte recovery tag.
  // returns 64 bytes public key.
  export function ecrecover(messageHash: ArrayBuffer, signature: ArrayBuffer): ArrayBuffer;

  // converts bytes to hex string.
  export function bytesToHex(bytes: ArrayBuffer): string;

  // returns 32 bytes shared secret
  export function sharedSecret(prvKey: ArrayBuffer, pubKey: ArrayBuffer): ArrayBuffer;
}
```

# IO

```typescript
export declare namespace io {
  // creates new file to write.
  export function create(path: string) : anyref;
  // opens file to read
  export function ropen(path: string) : anyref;

  export function write(fd: anyref, bytes : ArrayBuffer, offset : i32,  len: i32) : i32;

  export function read(fd: anyref, bytes : ArrayBuffer) : i32;

  export function close(fd: anyref) : void;
}
```

# Runtime

```typescript
export declare namespace sgx {
    
}
```