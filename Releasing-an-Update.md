### Build TensorFlow

Check out the *r2.0.doc.ai* branch at https://github.com/doc-ai/tensorflow and follow the *README_DOCAI_ANDROID.md* instructions for building TensorFlow for Android.

### Update This Repository

Replacing the following binaries with those you have just built. They will be managed by Git LFS. In *distribution/tensorflow/lib*:

- arm64-v8a/libnsync.a
- arm64-v8a/libprotobuf.so
- arm64-v8a/libtensorflow-core.a
- x86/libnsync.a
- x86/libprotobuf.so
- x86/libtensorflow-core.a
- x86_64/libnsync.a
- x86_64/libprotobuf.so
- x86_64/libtensorflow-core.a

### Prepare Jitpack release

Add these same files to our cloud hosting provider and update the *jitpack.sh* script. Update the README. Tag a new release and request it on Jitpack. Jitpack will build the AAR and make it available to later gradle requests.

~

Last Updated: 02/18/2021