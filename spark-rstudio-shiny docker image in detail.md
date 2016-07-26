# spark-rstudio-shiny docker image in detail

In  general, this image was based on the best practices for writing Dockerfiles ([link](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)). However, two recommendations were not followed:

* **Debian image**.
To be honest, the main reason to use ubutu in stead of debian was that I was not able to build the image from the debian:testing image because of a failure in a library installation. Probably, it was something temporal. Besides, I am more familiar with ubuntu and the installation process is simpler than Debian (see this [link](http://www.linuxadictos.com/debian-vs-ubuntu.html)). However, ubuntu size is 188 mb, whereas debian is 125 mb. Surprisingly, ubuntu is the most downloaded docker image ([see here](https://www.brianchristner.io/docker-image-base-os-size-comparison/)).
* **One process vs one application per container**.
Although docker strongly advises one process per container, I think that RStudio, Shiny and Spark processes should be in the same image. 
The first reason is, of course, simplicity since these processes share several R libraries and packages (see [here](http://stackoverflow.com/questions/29212887/rstudio-and-shiny-in-one-dockerfile)). Secondly, I tried unsuccessfully to connect a RStudio container with a different container with Spark, probably because of my lack of experience. Finally, it is also easier to distribute the Carina resources, one node for the Spark master, RStudio and Shiny servers and the other two nodes for the Spark workers. 

In the following lines, the docker file is described in detail:

1. In the head of the file, versions of R-base, R-studio and Shiny servers as well as the Spark are defined. Besides, the password of rstudio user can be easily changed here.
  ```sh 
  FROM ubuntu:14.04
  MAINTAINER asevilla@inbionova.com
  
  ## General ENV
  ## R-base,  R-studio and shiny versions
  ENV R_BASE_VERSION 3.3.1
  ENV RSTUDIO_SERVER_VERSION 0.99.1251
  ENV SHINY_SERVER_VERSION 1.4.2.786
  
  ## Password rstudio
  ENV PASSWORD rstudio
  
  ## Spark version
  ENV SPARK_VERSION 1.6.2
  ```
2. After that, Java8 and RStudio server dependencies are installed.  

  ```sh
  ## Install Java8 and RStudio server dependencies
  ## From relateiq/oracle-java8
  RUN echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list
  RUN echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list
  RUN echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | /usr/bin/debconf-set-selections
  RUN apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
  RUN apt-get -y update \
  && apt-get install -y --no-install-recommends \
      ca-certificates \
      gdebi-core \
      git \
      libapparmor1 \
      libedit2 \
      libcairo2-dev \
      libcurl4-openssl-dev \
      libssl1.0.0 \
      libssl-dev \
      libxml2-dev \
      libxt-dev \
      lsb-release \
      nano \
      psmisc \
      python-setuptools \
      openssh-client \
      oracle-java8-installer \
      software-properties-common \
      sudo \
      supervisor \
      pandoc \
      pandoc-citeproc \
      wget \
  && rm -rf /var/lib/apt/lists/
  ```
  
3. A critical step, Java home directory must be set, otherwise, Spark doesn't work properly. 
  ```sh
  ## Add Java binaries to PATH
  ENV JAVA_HOME /usr/lib/jvm/java-8-oracle/jre
  ENV PATH=$JAVA_HOME/bin:$PATH
  ```
4. R-base and RStudio server are installed as rocker/r-base and rocker/r-studio, respectively, with small changes.
  ```sh
  ## From  rocker/r-base
  ## Configure default locale, see https://github.com/rocker-org/rocker/issues/19
  RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen \
    && locale-gen en_US.utf8 \
    && /usr/sbin/update-locale LANG=en_US.UTF-8
  ENV LC_ALL en_US.UTF-8
  ENV LANG en_US.UTF-8
  
  ## R-studio as CRAN mirror
  RUN echo "deb http://cran.rstudio.com/bin/linux/ubuntu trusty/" | sudo tee -a /etc/apt/sources.list \
    && gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9 \
    && gpg -a --export E084DAB9 | sudo apt-key add -
  ## R-base
  ## From rocker/r-base
  RUN apt-get -y update \
    && apt-get install -y --no-install-recommends \
       littler \
       r-cran-littler \
       r-base=${R_BASE_VERSION}* \
  	   r-base-dev=${R_BASE_VERSION}* \
       r-recommended=${R_BASE_VERSION}* \
    && echo 'options(repos = c(CRAN = "https://cran.rstudio.com/"), download.file.method = "libcurl")' >> /etc/R/Rprofile.site \
    && echo 'source("/etc/R/Rprofile.site")' >> /etc/littler.r \
  	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r \
  	&& install.r docopt \
  	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds \
  ## Rstudio server
  ## From rocker/r-studio
    && wget -q https://s3.amazonaws.com/rstudio-dailybuilds/rstudio-server-${RSTUDIO_SERVER_VERSION}-amd64.deb \
    && dpkg -i rstudio-server-${RSTUDIO_SERVER_VERSION}-amd64.deb  \
    && rm rstudio-server-*-amd64.deb \
    && ln -s /usr/lib/rstudio-server/bin/pandoc/pandoc /usr/local/bin \
    && ln -s /usr/lib/rstudio-server/bin/pandoc/pandoc-citeproc /usr/local/bin \
    && wget https://github.com/jgm/pandoc-templates/archive/1.15.0.6.tar.gz \
    && mkdir -p /opt/pandoc/templates && tar zxf 1.15.0.6.tar.gz \
    && cp -r pandoc-templates*/* /opt/pandoc/templates && rm -rf pandoc-templates* \
    && mkdir /root/.pandoc && ln -s /opt/pandoc/templates /root/.pandoc/templates \
    && rm -rf /var/lib/apt/lists/
  ## Add R-base, RStudio binaries to PATH
  ENV PATH /usr/lib/rstudio-server/bin/:$PATH
  ENV PATH /usr/local/bin/:$PATH
  ```
5. Devtools and Shiny installation.
  ```sh
  ## Install devtools and Shiny
  RUN install.r devtools
  RUN R -e "install.packages(c('shiny','rmarkdown'), repos='https://cran.rstudio.com/')"
  ```
  
6. If additional R packages are needed, they can be installed using the following templates for CRAN and github.
  ```sh
  ## Install additional R packages from CRAN or github
  ## RUN install.r dplyr
  ## RUN R -e "devtools::install_github('rstudio/sparklyr')"
  ```
  
7. Shiny server installation.
  ```sh
  ## Install Shiny server
  RUN wget -q https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-${SHINY_SERVER_VERSION}-amd64.deb \
  && gdebi --n shiny-server-${SHINY_SERVER_VERSION}-amd64.deb \
  && rm shiny-server-*-amd64.deb \
  && cp -R /usr/local/lib/R/site-library/shiny/examples/* /srv/shiny-server/ \
  && rm -rf /var/lib/apt/lists/
  ```
  
8. Another critical step, rstudio user is created. Importantly,  /home/rstudio and /srv/shiny-server folders owner is changed since they are owned by root after RStudio and Shiny installation. Additionally, a symlink to the /srv/shiny-server folder was created to easily access this folder in RStudio.
  ```sh
  ## A default user system configuration
  RUN useradd -m -d /home/rstudio rstudio \
    && echo "rstudio:${PASSWORD}" | chpasswd \
    && chown -R rstudio /home/rstudio \
    && chown -R rstudio /srv/shiny-server \
    && ln -s /srv/shiny-server /home/rstudio/
  ```
  
9. Install Spark pre-built for Hadoop 2.6
  ```sh
  ## Install Spark
  ## From https://www.anchormen.nl/spark-docker/
  RUN wget http://apache.mirror.triple-it.nl/spark/spark-${SPARK_VERSION}/spark-${SPARK_VERSION}-bin-hadoop2.6.tgz \
  &&  tar -xzf spark-${SPARK_VERSION}-bin-hadoop2.6.tgz \
  &&  mv spark-${SPARK_VERSION}-bin-hadoop2.6 /opt/spark \
  &&  rm spark-${SPARK_VERSION}-bin-hadoop2.6.tgz
  ```
  
10. A very important step, Spark home directory must be set in the R environment, otherwise, SparkR package doesn't work properly. 
  ```sh
  ENV SPARK_HOME /opt/spark
  ENV PATH $PATH:$SPARK_HOME/bin
  ## Set SPARK_HOME and the Spark installation directory in R environment
  RUN echo "SPARK_HOME=$SPARK_HOME" >> /etc/R/Renviron.site
  RUN echo "spark.install.dir=/opt/spark" >> /etc/R/Renviron.site
  ```
  
11. This part is specific for Carina since there is no kernel memory limit support and java renders a error code when big datasets are used.
To avoid that, java is limited to 4GB as well as each worker in the worker.conf file.
  ```sh
  ## Carina has some limitations regarding memory assignment
  ## and the following restriction should be added to avoid java errors
  RUN echo "_JAVA_OPTIONS=-Xmx4g" >> /etc/R/Renviron.site
  ```
  
12. Configuration files for Supervisor, go to [here](https://docs.docker.com/engine/admin/using_supervisord/) for more details.
  ```sh
  ## Add conf files [to be used by supervisord for running spark master/worker]
  COPY master.conf /opt/conf/master.conf
  COPY worker.conf /opt/conf/worker.conf
  ```
  
13. Finally, Spark master UI, Shiny and Rstudio servers ports are exposed.
  ```sh
  ## Expose port 8080 for spark master UI, 3838 for Shiny and 8787 for Rstudio
  EXPOSE 8080
  EXPOSE 3838
  EXPOSE 8787
  CMD ["/usr/bin/supervisord"]
  ```
