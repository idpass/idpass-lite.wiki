The API's design uses Google's protocol buffer serialization format. Structures are created, initialized, serialized and de-serialized in an API call.  

```c++
#include "idpass.h"
#include "proto/api/api.pb.h"

void initialize_snippet() 
{
    unsigned char signaturekey[64];
    unsigned char encryptionkey[32];

    idpass_lite_generate_secret_signature_key(signaturekey, 64);
    idpass_lite_generate_encryption_key(encryptionkey, 32);

    api::KeySet keyset;
    keyset.set_encryptionkey(encryptionkey, 32);
    keyset.set_signaturekey(signaturekey, 64);

    std::vector<unsigned char> keysetbuf(keyset.ByteSizeLong());
    keyset.SerializeToArray(keysetbuf.data(), keysetbuf.size());

    void* self = idpass_lite_init(keysetbuf.data(), keysetbuf.size(), nullptr, 0);
}
```

The `idpass.h` header file exposes a `C` API. However, the internal implementation uses `C++` due to the following:
- Google's protocol buffers is natively in `C++`
- Dlib is purely in `C++`

   