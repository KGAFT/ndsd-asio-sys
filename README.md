If you have problems with function ASIOSetSampleRate and ASIOGetSampleRate it is an msvc bug,
 go to your asio sdk, find asio.h and replace this:

```
#if IEEE754_64FLOAT
	typedef double ASIOSampleRate;
#else
	typedef struct ASIOSampleRate {
		char ieee[8];
	} ASIOSampleRate;
#endif
```

with this: 

```
typedef double ASIOSampleRate;
```