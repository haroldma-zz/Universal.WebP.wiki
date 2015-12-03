Decode:

1. `GetDecoderVersion` (`WebPGetDecoderVersion`) - Gets the decoder version.
2. `GetSizeAsync` (`WebPGetInfo`) - Gets the image width and height. Will also validate the WebP image header.
3. `DecodeRgbaAsync` (`WebPDecodeRGBA`) - Decodes the input to BGRA image samples in [b0, g0, r0, a0, b1, g1, r1, a1, ...] order.
4. `DecodeArgbAsync` (`WebPDecodeARGB`) - Decodes the input to RGBA image samples in [r0, g0, b0, a0, r1, g1, b1, a1, ...] order.
5. `DecodeBgraAsync` (`WebPDecodeBGRA`) - Decodes the input to ARGB image samples in [a0, r0, g0, b0, a1, r1, g1, b1, ...] order.
6. `DecodeBgrAsync` (`WebPDecodeBGR`) - Decodes the input to BGR image samples in [b0, g0, r0, b1, g1, r1, ...] order.
7. `DecodeRgbAsync` (`WebPDecodeRGB`) - Decodes the input to RGB image samples in [r0, g0, b0, r1, g1, b1, ...] order.

Encode:

Under development.