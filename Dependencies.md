# TCC VSSS - [Authors](Authors) #

> Very Small Size Soccer TCC Project.<p>
> Vision system for a VSS robot soccer team for PUC-PR.<p>
>
># Installation: #
>
> Run InstallDependencies as sudo <p>
>	sudo ./InstallDependencies
>
>
> # OpenCV: #
> Clone opencv in a new directory (ex.: /tmp): 
>	git clone https://github.com/opencv/opencv.git
>
>Install steps:
>	- cd ~/opencv
>	- mkdir build
>	- cd build
>	- cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
>	- sudo make install
>
> ## Pipeline CICD: ##
> Integration with gitlab CICD.
>
> VSS project uses a docker image uploaded to dockerhub based on a docker file created by the team.
> 
> See: [dockerfile](Dockerfile)
