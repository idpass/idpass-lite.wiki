## API

- [`idpass_lite_add_certificates`](#idpass_lite_add_certificates)
- [`idpass_lite_add_revoked_key`](#idpass_lite_add_revoked_key)
- [`idpass_lite_card_decrypt`](#idpass_lite_card_decrypt)
- [`idpass_lite_compare_face_photo`](#idpass_lite_compare_face_photo)
- [`idpass_lite_compare_face_template`](#idpass_lite_compare_face_template)
- [`idpass_lite_compute_hash`](#idpass_lite_compute_hash)
- [`idpass_lite_create_card_with_face`](#idpass_lite_create_card_with_face)
- [`idpass_lite_decrypt_with_card`](#idpass_lite_decrypt_with_card)
- [`idpass_lite_encrypt_with_card`](#idpass_lite_encrypt_with_card)
- [`idpass_lite_face128d`](#idpass_lite_face128d)
- [`idpass_lite_face128dbuf`](#idpass_lite_face128dbuf)
- [`idpass_lite_face64d`](#idpass_lite_face64d)
- [`idpass_lite_face64dbuf`](#idpass_lite_face64dbuf)
- [`idpass_lite_freemem`](#idpass_lite_freemem)
- [`idpass_lite_generate_child_certificate`](#idpass_lite_generate_child_certificate)
- [`idpass_lite_generate_encryption_key`](#idpass_lite_generate_encryption_key)
- [`idpass_lite_generate_root_certificate`](#idpass_lite_generate_root_certificate)
- [`idpass_lite_generate_secret_signature_keypair`](#idpass_lite_generate_secret_signature_keypair)
- [`idpass_lite_init`](#idpass_lite_init)
- [`idpass_lite_ioctl`](#idpass_lite_ioctl)
- [`idpass_lite_qrpixel`](#idpass_lite_qrpixel)
- [`idpass_lite_qrpixel2`](#idpass_lite_qrpixel2)
- [`idpass_lite_saveToBitmap`](#idpass_lite_saveToBitmap)
- [`idpass_lite_sign_with_card`](#idpass_lite_sign_with_card)
- [`idpass_lite_uio`](#idpass_lite_uio)
- [`idpass_lite_verify_card_signature`](#idpass_lite_verify_card_signature)
- [`idpass_lite_verify_card_with_face`](#idpass_lite_verify_card_with_face)
- [`idpass_lite_verify_card_with_pin`](#idpass_lite_verify_card_with_pin)
- [`idpass_lite_verify_certificate`](#idpass_lite_verify_certificate)
- [`idpass_lite_verify_with_card`](#idpass_lite_verify_with_card)

## Classes

- `api::Certificates`
- `api::Ident`
- `api::Idents`
- `api::KeySet`
- `idpass::CardAccess`
- `idpass::CardDetails`
- `idpass::Certificate`
- `idpass::Date`
- `idpass::Dictionary`
- `idpass::IDPassCard`
- `idpass::IDPassCards`
- `idpass::Pair`
- `idpass::PostalAddress`
- `idpass::PublicSignedIDPassCard`
- `idpass::SignedIDPassCard`

---

### `idpass_lite_add_certificates`

Adds intermediate certificates into the calling context. Cards created, thereafter, shall attach these certificates into the issued QR code ID. Intermediate certificates can only be added into the calling context after it is initialized with root certificates.

```cpp
int idpass_lite_add_certificates(
    void* self,
    unsigned char* certs_buf,
    int certs_buf_len
);
```

**Params:**

- `self` : The calling context.
- `certs_buf` : The list of intermediate certificates.
- `certs_buf_len` : The bytes length of `certs_buf`.

**Return:**

Returns `0` on success.

### `idpass_lite_add_revoked_key`

Generate an intermediate certificate with the provided secret key of signer and public key of the intermediate certificate.

```cpp
int idpass_lite_add_revoked_key(
    unsigned char* pubkey,
    int pubkey_len
);
```

**Params:**

- `pubkey` : The public key to be revoked.
- `pubkey_len` : Length in bytes of `pubkey`.

**Return:**

Returns `0` on success.

### `idpass_lite_card_decrypt`

Symmetric decryption of the fullcard QR code ID.

```cpp
int idpass_lite_card_decrypt(
    void* self,
    unsigned char* ecard_buf,
    int* ecard_buf_len,
    unsigned char* key,
    int key_len
);
```

**Params:**

- `self` : The calling context.
- `ecard_buf` : The fullcard bytes.
- `ecard_buf_len` : Length in bytes of `ecard_buf`.
- `key` : The AEAD symmetric decryption key.
- `key_len` : Length in bytes of `key`.

**Return:**

Returns `0` on success. The decrypted content is stored in `ecard_buf`.

### `idpass_lite_compare_face_photo`

TODO: Add method description.

```cpp
int idpass_lite_compare_face_photo(
    void* self,
    char* face1,
    int face1_len,
    char* face2,
    int face2_len,
    float* fdiff
);
```

**Params:**

TODO: Add params description.

- `self` : The calling context.
- `face1`
- `face1_len`
- `face2`
- `face2_len`
- `fdiff`

**Return:**

TODO: Add return description

### `idpass_lite_compare_face_template`

Substracts two faces `face1` and `face2` and stores the result into `fdiff`.

```cpp
int idpass_lite_compare_face_template(
    unsigned char* face1,
    int face1_len,
    unsigned char* face2,
    int face2_len,
    float* fdiff
);
```

**Params:**

- `self` : The calling context.
- `face1` : The first face input.
- `face1_len` : Length in bytes of `face1`.
- `face2` : The second face input.
- `face2_len` : Length in bytes of `face2`.
- `fdiff` : Where to store the computation result.

**Return:**

Returns `0` on success.

### `idpass_lite_compute_hash`

TODO: Add method description.

```cpp
int idpass_lite_compute_hash(
    unsigned char* data,
    int data_len,
    unsigned char* hash,
    int hash_len
);
```

**Params:**

TODO: Add params description.

- `data`
- `data_len`
- `hash`
- `hash_len`

**Return:**

TODO: Add return description.

### `idpass_lite_create_card_with_face`

Returns a QR code ID of a registered identity.

```cpp
unsigned char* idpass_lite_create_card_with_face(
    void* self,
    int* outlen,
    unsigned char* ident_buf,
    int ident_buf_len
);
```

**Params:**

- `self` : The calling context.
- `outlen` : Bytes length of returned bytes.
- `ident_buf` : The personal details of the registered identity.
- `ident_buf_len` : Bytes length of `ident_buf`.

**Return:**

Returns an encrypted QR code ID.

### `idpass_lite_decrypt_with_card`

Asymmetric decryption of a ciphertext using a provided secret key.

```cpp
unsigned char* idpass_lite_decrypt_with_card(
    void* self,
    int* outlen,
    unsigned char* fullcard,
    int fullcard_len,
    unsigned char* encrypted,
    int encrypted_len
);
```

**Params:**

- `self` : The calling context.
- `outlen` : The bytes length of decrypted text.
- `fullcard` : The QR code ID content.
- `fullcard_len` : The bytes length of `fullcard`.
- `encrypted` : The encrypted data.
- `encrypted_len` : The bytes length of `encrypted`.

**Return:**

Returns the decrypted text.

### `idpass_lite_encrypt_with_card`

Encrypt data with user's QR code ID.

```cpp
unsigned char* idpass_lite_encrypt_with_card(
    void* self,
    int* outlen,
    unsigned char* encrypted_card,
    int encrypted_card_len,
    unsigned char* data,
    int data_len
);
```

**Params:**

- `self` : The calling context.
- `outlen` : Bytes length of encrypted data.
- `encrypted_card` : User's QR code ID.
- `encrypted_card_len` : Bytes length of `encrypted_card`.
- `data` : The input data to be encrypted.
- `data_len` : Bytes length of `data`.

**Return:**

Returns the encrypted data.

### `idpass_lite_face128d`

Computes full facial dimension of a face.

```cpp
int idpass_lite_face128d(
    void* self,
    char* photo,
    int photo_len,
    float* facearray
);
```

**Params:**

- `self` : The calling context.
- `photo` : The face photo.
- `photo_len` : Bytes length of `photo`.
- `facearray` : A float[128] array with 4 bytes per float.

**Return:**

Returns the count of detected faces in `photo`.

### `idpass_lite_face128dbuf`

Computes full facial dimension of a face.

```cpp
int idpass_lite_face128dbuf(
    void* self,
    char* photo,
    int photo_len,
    unsigned char* buf
);
```

**Params:**

- `self` : The calling context.
- `photo` : The face photo.
- `photo_len` : Bytes length in `photo`.
- `buf` : The facial dimension float[128] as bytes.

**Return:**

Returns the count of detected faces in `photo`.

### `idpass_lite_face64d`

Computes half facial dimension of a face.

```cpp
int idpass_lite_face64d(
    void* self,
    char* photo,
    int photo_len,
    float* facearray
);
```

**Params:**

- `self` : The calling context.
- `photo` : The face photo.
- `photo_len` : Bytes length of `photo`.
- `facearray` : The float[64] with 2 bytes per float.

**Return:**

Returns the count of detected faces in `photo`.

### `idpass_lite_face64dbuf`

Computes half facial dimension of a face.

```cpp
int idpass_lite_face64dbuf(
    void* self,
    char* photo,
    int photo_len,
    unsigned char* buf
);
```

**Params:**

- `self` : The calling context.
- `photo` : The face photo.
- `photo_len` : Bytes length of `photo`.
- `facearray` : The float[64] with 2 bytes per float in byte array format.

**Return:**

Returns the count of detected faces in `photo`.

### `idpass_lite_freemem`

Explicitely frees up memory blocks returned by context.

```cpp
void idpass_lite_freemem(
    void* self,
    void* buf
);
```

**Params:**

- `self` : The calling context.
- `buf` : Memory address returned by context.

### `idpass_lite_generate_child_certificate`

Generate an intermediate certificate with the provided secret key of signer and public key of the intermediate certificate.

```cpp
unsigned char* idpass_lite_generate_child_certificate(
    const unsigned char* parent_skpk,
    int parent_skpk_len,
    const unsigned char* child_pubkey,
    int child_pubkey_len,
    int* outlen
);
```

**Params:**

- `self` : The calling context.
- `parent_skpk` : The private key of the signer.
- `parent_skpk_len` : The length in bytes of `parent_skpk`.
- `child_pubkey` : The public key of to-be-signed certificate.
- `child_pubkey_len` : The length in bytes of `child_pubkey`.
- `outlen` : The length in bytes of returned signed intermediate certificate.

**Return:**

Returns a signed intermediate certificate.

### `idpass_lite_generate_encryption_key`

Generates an AEAD symmetric encryption key.

```cpp
int idpass_lite_generate_encryption_key(
    unsigned char* key,
    int key_len
);
```

**Params:**

- `self` : The calling context.
- `key` : The generated encryption key.
- `key_len` : The length in bytes of the generated encryption key.

**Return:**

Returns `0` on success.

### `idpass_lite_generate_root_certificate`

Generate a self-signed certificate with the provided secret key.

```cpp
unsigned char* idpass_lite_generate_root_certificate(
    unsigned char* skpk,
    int skpk_len,
    int* outlen
);
```

**Params:**

- `skpk` : The certificates private key.
- `skpk_len` : The bytes length of `skpk`.
- `outlen` : The bytes length of returned self-signed certificate.

**Return:**

Returns a self-sign certificate with the provided private key.

### `idpass_lite_generate_secret_signature_keypair`

Generate an ED25519 key.

```cpp
int idpass_lite_generate_secret_signature_keypair(
    unsigned char* pk,
    int pklen,
    unsigned char* sk,
    int sklen
);
```

**Params:**

TODO: Add params description.

- `pk`
- `pklen`
- `sk`
- `sklen`

**Return:**

Returns `0` on success.

### `idpass_lite_init`

The main initilizationfunction of the library.

```cpp
void* idpass_lite_init(
    unsigned char* keyset_buf,
    int keyset_buf_len,
    unsigned char* rootcerts_buf,
    int rootcerts_buf_len
);
```

**Params:**

- `keyset_buf` : The cryptographic key settings for the context.
- `keyset_buf_len` : Length in bytes of `keyset_buf`.
- `rootcerts_buf` : The root certificates for the context.
- `rootcerts_buf_len` : The length in bytes of `rootcerts_buf`.

**Return:**

`void*` Returns the library context.

### `idpass_lite_ioctl`

A generic function to adjust settings of the calling context. It consist of a sub-command prefix by IOCTL_* followed by command-specific parameters.

```cpp
void* idpass_lite_ioctl(
    void* self,
    int* outlen,
    unsigned char* iobuf,
    int iobuf_len
);
```

**Params:**

- `self` : The calling context.
- `outlen` : The count of bytes returned.
- `iobuf` : The input/output command buffer.
- `iobuf_len` : The bytes length of `iobuf` parameter.

**Return:**

`void*` Command-specific returned data buffer.

### `idpass_lite_qrpixel`

Returns the QR code bitmap of data.

```cpp
unsigned char* idpass_lite_qrpixel(
    void* self,
    const unsigned char* data,
    int data_len,
    int* qrsize
);
```

**Params:**

- `self` : The calling context.
- `data` : The input data.
- `data_len` : Bytes length of data.
- `qrsize` : The square side dimension of QR code.

**Return:**

The bitmap representation of `data`.

### `idpass_lite_qrpixel2`

Returns the QR code bitmap of data.

```cpp
unsigned char* idpass_lite_qrpixel2(
    void* self,
    int* outlen,
    const unsigned char* data,
    int data_len,
    int* qrsize
);
```

**Params:**

- `self` : The calling context.
- `outlen` : The bytes length of returned data.
- `data` : The input data.
- `data_len` : Bytes length of `data`.
- `qrsize` : The square side dimension of QR code.

**Return:**

The bitmap representation of `data`.

### `idpass_lite_saveToBitmap`

Saves the QR code data into a bitmap file.

```cpp
int idpass_lite_saveToBitmap(
    void* self,
    unsigned char* data,
    int data_len,
    const char* bitmapfile
);
```

**Params:**

- `self` : The calling context.
- `data` : The QR code content data.
- `data_len` : Bytes length of `data`.
- `bitmapfile` : The output filename.

**Return:**

Returns `0` on successful file save.

### `idpass_lite_sign_with_card`

Signs data with user's QR code ID.

```cpp
int idpass_lite_sign_with_card(
    void* self,
    unsigned char* sig,
    int sig_len,
    unsigned char* encrypted_card,
    int encrypted_card_len,
    unsigned char* data,
    int data_len
);
```

**Params:**

- `self` : The calling context.
- `outlen` : Bytes length of returned signature.
- `encrypted_card` : User's QR code ID.
- `encrypted_card_len` : Bytes length of `encrypted_card`.
- `data` : The input data to be signed.
- `data_len` : Bytes length of `data`.

**Return:**

Returns the signature.

### `idpass_lite_uio

Experimential test of length-prefixed returned blob.

```cpp
unsigned char* idpass_lite_uio(
    void* self,
    int typ
);
```

**Params:**

- `self` : The calling context.
- `typ` : Generic type parameter.

**Return:**

Returns a 4 bytes length-prefix byte array.

### `idpass_lite_verify_card_signature`

TODO: Add method description.

```cpp
int idpass_lite_verify_card_signature(
    void* self,
    unsigned char* fullcard,
    int fullcard_len,
    int skipcheckcert
);
```

**Params:**

TODO: Add params description.

- `self`
- `fullcard`
- `fullcard_len`
- `skipcheckcert`

**Return:**

TODO: Add return description.

### `idpass_lite_verify_card_with_face`

Verify user's QR code ID against a matching photo.

```cpp
unsigned char* idpass_lite_verify_card_with_face(
    void* self,
    int* outlen,
    unsigned char* encrypted_card,
    int encrypted_card_len,
    char* photo,
    int photo_len
);
```

**Params:**

- `self` : The calling context.
- `outlen` : Bytes length of returned bytes.
- `encrypted_card` : The user's QR code ID.
- `encrypted_card_len` : Bytes length of `encrypted_card`.
- `photo` : The ID owner's photo capture.
- `photo_len` : Length in bytes of `photo`.

**Return:**

Returns the user's `CardDetails` if there is facial match.

### `idpass_lite_verify_card_with_pin`

Verify user's QR code ID against a matching pin.

```cpp
unsigned char* idpass_lite_verify_card_with_pin(
    void* self,
    int* outlen,
    unsigned char* encrypted_card,
    int encrypted_card_len,
    const char* pin
);
```

**Params:**

- `self` : The calling context.
- `outlen` : Bytes length of returned bytes.
- `encrypted_card` : The user's QR code ID.
- `encrypted_card_len` : Bytes length of `encrypted_card`.
- `pin` : The ID owner's secret pin code.

**Return:**

Returns the user's `CardDetails` if there is pin match.

### `idpass_lite_verify_certificate`

Verifies the fullcard's attached certificate against the root certificate configured in the context.

```cpp
int idpass_lite_verify_certificate(
    void* self,
    unsigned char* fullcard,
    int fullcard_len
);
```

**Params:**

- `self` : The calling context.
- `certs_buf` : The fullcard bytes content.
- `certs_buf_len` : The bytes length of `certs_buf`.

**Return:**

Returns `0` if the card has no attached certificates. Returns greater than `0` if the attached certificates is validated against a root certificate. Returns `-1` if the attached certificates fails to validate.

### `idpass_lite_verify_with_card`

Verify the signature of msg using `pubkey`.

```cpp
int idpass_lite_verify_with_card(
    void* self,
    unsigned char* msg,
    int msg_len,
    unsigned char* signature,
    int signature_len,
    unsigned char* pubkey,
    int pubkey_len
);
```

**Params:**

- `self` : The calling context.
- `msg` : The message.
- `msg_len` : Length in bytes of `message`.
- `signature` : Signature of `message`.
- `signature_len` : The length in bytes of `signature`.
- `pubkey` : Public key that generated the `signature`.
- `pubkey_len` : Length in bytes of `pubkey`.

**Return:**

Returns `0` if `pubkey` verifies `signature` of message.
