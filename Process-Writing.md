&copy; 2023, Jeff Pettineo 

# Form Configuration and Release Process 

**NOTE:** Any material in brackets has been redacted. 

The following process flow diagram traces the steps for form configuration and release using the [REDACTED] system. 

## Form Configuration and Release Process Flow Diagram 
![form-testing](https://github.com/J-Pettineo/Writing_Samples/assets/7788634/d89fc9e7-51f7-43e8-abbd-c141c21a8217)

## Form Configuration and Release Process Description 

***Process Start.***

**PRODUCT DEVELOPMENT** 
1. Start.
2. Wait for Underwriting to complete rate development. 
3. Rates complete?
    * If yes, proceed to [Store form in Product Folder](#store). 
    * If no, wait for rate process development to be completed. 
4. <a name="store">Store form in Product Folder</a>. 
5. Map form. 
6. <a name="loadform">Load form (subprocess)</a>. 
7. Additional form? 
    * If yes, go to [Load form](#loadform) 
    * If no, continue to [Generate number range](#generate). 
8. <a name="generate">Generate number range.</a>
9. Notify Compliance. 
10. Wait for Compliance response. 
11. Receive notification from Compliance. 
12. Release form. 
13. End.

**COMPLIANCE**
1. Start.
2. Receive request from Product Development. 
3. Configure form.
4. Notify Product Development. 
5. **End.**

**SYSTEM**

Inputs:
* Form File 
* [REDACTED] Data 
* Flag set to active 

Outputs:
* Associated number range 

*** Process End. ***