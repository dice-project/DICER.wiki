DICER leverages the DICE Deployment Specific Metamodel (DDSM), which can be directly used to create DICER-processable models. The metamodel is included in the DICER project. Right now DICER does not provide its own GUI and operates as a simple java tool, runnable from the command line. To create the input models, you can use the Eclipse Reflective Ecore Model Diagram Editor, available at the following url:

http://dynamicgmf.sourceforge.net

You can download the 0.2.1 version (direct binary download url ()). Unzip the downloaded file and copy and paste extracted .jar into the "plugins" folder of your Eclipse installation.

The plugin requires the following additional Eclipse plugins:

3. [Ecore Tools](http://www.eclipse.org/ecoretools/): from the download tab, choose the 3.1.x Nightly update site. You can install just the Ecore Diagram Editor and the Ecore Diargam Editor SDK items. 

1. [GMF](http://www.eclipse.org/modeling/gmp/): use this [update site](http://download.eclipse.org/modeling/gmp/gmf-runtime/updates/releases/) to install just the necessary GMF Runtime plugin.

2. [EMF](https://eclipse.org/modeling/emf/): use this [update site] (http://download.eclipse.org/modeling/emf/updates/releases/). You can install just one of the available EMF SDK items (suggested version 2.4.2).

At this step the required environment for creating EMF models from an Ecore metamodel is ready and the "Reflective Ecore Diagram Editor" option from the "New" wizard should be now available, as shown in the following screenshot:

![alt text](https://github.com/DICERs/DICER/blob/master/doc/images/reflective-ecore-diagram.png "New wizar with Reflective Ecore Diagram Editor option.")