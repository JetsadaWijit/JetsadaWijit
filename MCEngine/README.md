# MCEngine

[MCEngine](https://github.com/MCEngine)

Hub organization. If there are any shared packages used across multiple plugins, they will be created here.

## Architecture

This is the central organization. We have created numerous other organizations dedicated to specific plugins.  
Please note that only the organizations declared here are officially created by MCEngine.

Our architecture is based on main plugins acting as libraries for their own extensions.  
This modular approach allows you to easily plug in and remove extensions without modifying the main plugin's core code. This design provides several key benefits:

- **For Developers:** It makes it significantly easier to create custom third-party extensions without needing to rely solely on our official ones.
- **For Server Owners:** It provides the ultimate flexibility to choose exactly which extensions they want to use, tailoring the server to their specific needs.

Projects here are built with AI agent support.
