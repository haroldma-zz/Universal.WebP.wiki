Before you can build the `Universal.WebP.VSIX` project you must prepare all the necessary binary.  

1. Build the `Universal.WebP` project for all configurations (`Build`,`Debug`) and platforms (`x86`, `x64` and `ARM`).  
2. Placed the binary in the corresponding locations of the VSIX project. **This is done automatically with `Post-Build` scripts.**
3. Build `Universal.WebP.VSIX` in the release configuration.
4. Locate the resulting `.vsix` file located at `Universal.WebP.VSIX\bin\Release\`