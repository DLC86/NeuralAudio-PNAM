# NeuralAudio PNAM 0.2.1 — draft

- Support fixed and learnable HyperNetwork activations in PNAM HyperA2 and neural FiLMA2, including Full, Lite and packed models.
- Recognize Fasttanh acoustic A2 in the specialized block processing path.
- Preserve the existing activation and serialized weight layout for older models.
- Builds and packaged artifacts are validated by the draft workflow before upload. Raspberry Pi binaries are cross-compiled, not hardware-tested.
