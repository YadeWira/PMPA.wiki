# How it works

A short tour; [doc/CODEC.md](https://github.com/YadeWira/PMPA/blob/main/doc/CODEC.md)
has every detail and every measurement.

1. **The file is cut into segments** that tile it: frames, tags, and bytes
   that are neither. A mistake there can only cost compression, never a
   byte: the segments are joined back as they were.
2. **Each frame is read down to its fields.** Layer III: the side
   information, the scalefactors, the Huffman-coded values (decoded to
   numbers), and where the bit reservoir puts each frame's data. Layer I
   and II: the allocation, scale factors and samples. Each part is checked
   to be written back exactly; what is not (rare) goes as bits.
3. **Every field is coded by a model** that predicts it from what came
   before: the same field in the last frame or granule, the neighbouring
   values in frequency and in time, the other channel, the quantization
   step. Several predictions are mixed (a logistic mixer, as in PAQ) and
   drive a binary arithmetic coder.
4. **What can be computed is not stored.** A Layer III granule's
   `part2_3_length` is what its scalefactors and values come to when coded
   again; a CRC is one decision ("it is the one the frame gives").
5. **The stream is verified** before anything is written: decoded (on a
   second thread, as it is written, when there is one) and compared with
   the input. A file that would not come back is stored as it is.
6. **The `.pmpa`** holds the stream, the original's size, its BLAKE3 hash
   and its extension.

What paid the most, measured: deriving `part2_3_length` instead of sending
it (194 KB on 24 MB of MP3), and, for Layer II, coding each sample from the
two before it in its subband with their signs and a linear prediction
(83.3% to 76.5% of the size on 10 files).
