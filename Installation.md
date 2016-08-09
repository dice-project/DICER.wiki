In order to user DICER you can either download one of the released binary, or directly compile the source code. In this second case you need maven installed and then you can just execute the following commands:

    git clone https://github.com/DICERs/DICER.git
    cd DICER
    mvn clean package

Make sure to put the compiled artifact in the same folder in which the metamodels/ and transformations/ folders are located ( the root folder in the case you checkout the source code).