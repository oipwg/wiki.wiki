### UIIs  
A Unified Index Identifier (UII), commonly termed a UniDex Address, is a reference to a resource in the Universal Index that specifies, at a minimum, an **OIPTXID**, a cryptographic hash identifying the transaction in the protocol-specified blockchain where the beginning of a [Signed Message]() (SM) can be located. Properly formed and sent **Signed Messages** result in the creation of new [UniDex resources](unidex.md#resources). The most common type, **Artifacts**, are used for the permissionless publishing and consumption of digital media, supporting both free and commercial distribution.

Optionally, the UII can also specify the application the user wishes to use to browse the specified Artifact. The UII can also, optionally, specify an action that should be done with the Artifact, or a specified fragment of it.  

A UII can also, optionally, specify a human readable [Universal Publisher Name]() (URN) and, also optionally, a [Resource Name]() (URN) instead of relying entirely on cryptographic identifiers.  

UIIs share a number of commonalities with URLs, some URLs point to UIIs hosted on a web server delivered using HTTP, and there is no reason that the UII format cannot be natively read in a web browser which supports the OIP, but the two address formats should **not** be used interchangeably.  

Most unidex browsers display the UII of an artifact above it in an address bar, in the same way web browsers display the URL of a web page, but in some specialized applications it may be more appropriate to display the UII in other ways. A typical UII could have the form **oipw:alexandria/exampleVlogger/latest/**, which indicates a protocol (oipw), an application (alexandria), a Universal Publisher Name (exampleVlogger), and a Publishers Artifact Name (latest).

#### Syntax

Every OIP UII conforms to the following syntax:  
<pre>
**scheme:application/resource/[#fragment][!action][?query]**
</pre>
which comprises:  

*  the **scheme**   
*  an **application**  
*  a **resource**, which can be specified in any of the following ways:
	*  OIPTXID  
	*  UPA/  
	*  UPA/ArtID  
	*  UPA/PAN  
	*  UPN/  
	*  UPN/ArtID  
	*  UPN/PAN
*  a **fragment**  
*  an **action**  
*  a **query**  

oipw:alexandria/BobDylan/BloodOnTheTracks/#9!payMinPlay  
oips:tokenlymusic/BobDylan/Desire/!playAll  
oipe://BobDylan/BlondeOnBlonde/#1?latestComment  


OIPS, OIPW and OIPE  
Variations on the scheme used in UIIs to indicate the method the index shall be located:  
OIPS means to use a Secure (local) resource to locate the index.
OIPW means to use a Web-hosted web server to locate the index.
OIPE means to use the Ethereum World Computer to locate the index.