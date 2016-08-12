In order to user DICER you can either download one of the available releases, or directly compile the source code. 
In the case you download the from one of the gihtub [releases](https://github.com/DICERs/DICER/releases), you can find all you need to start using DICER in the available dicer-full.zip binary. Here is the content of the dicer-full.zip artifact:

	tree dicer-full/
	dicer-full/
	├── dicer-core-0.1.0.jar
	├── metamodels
	│   ├── ddsm.ecore
	│   ├── ddsm.ecore.oclas
	│   ├── tosca.ecore
	│   └── tosca.genmodel
	├── models
	│   ├── storm_cluster.xmi
	│   ├── storm_cluster.xmi_diagram
	│   ├── storm_deployment.xmi
	│   └── storm_deployment.xmi_diagram
	└── transformations
	    ├── ddsm2tosca.asm
	    ├── ddsm2tosca.atl
	    └── ddsm2tosca.emftvm

	3 directories, 12 files

It contains the required Ecore metamodels, the ATL transformation and the java artifact running the DICER as a whole. Moreover some examples are released under the models/ folder to try using the DICER. Each of these component of the dicer-full.zip artifact is also released separately. By using the release the installation phase ends with the download of the dicer-full.zip artifact itseld.
In order to create more input models right now you can leverage the dynamicgmf Eclipse plugin, as described in the requirement section.

In the case you want to checout and compile the source code you can compile the DICER with maven. :
Make sure to put the compiled artifact in the same folder in which the metamodels/ and transformations/ folders are located ( the root folder in the case you checkout the source code). You may using the following commands:

    git clone https://github.com/DICERs/DICER.git
    cd DICER
    mvn clean package
    cd dicer-core
    cp dicer-core/target/dicer-core-0.1.0.jar .