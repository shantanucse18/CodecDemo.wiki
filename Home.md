Welcome to the CodecDemo wiki! This project is intended to compile some codecs for android platform.

**Opus:**
Currently fixed point opus codec is compiled in this project. You can include floating point opus encoding. To do this change the following settings

`Android.mk`
`LOCAL_CFLAGS -> remove -DDISABLE_FLOAT_API and add -DFLOATING_POINT=1`
`LOCAL_C_INCLUDES += $(OPUS_PATH)/silk/float`


