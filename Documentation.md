# DrupalCamp Transylvania website documentation
This is the repository for [DrupalCamp Transylvania](drupaltransylvania.camp) website. The website is under development right now. You can see how to set up the website locally and some other things about the development.

## Setting up Git
After you set the [initial configurations for Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) and you added your [SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/), you can clone the repository. 
## Setting up docker
The website has support for Docker containers so everybody can have the same development environment. If you want to use other solutions, you can do it on your own. In case that you want to use the Docker services, you have to [install Docker](https://docs.docker.com/engine/installation/) locally. The website also needs[ Docker Compose](https://docs.docker.com/compose/install/) to have installed. 

The configurations are similar to [Docker4Drupal](https://docker4drupal.readthedocs.io/en/latest/) configurations, with a minimal change for the front container used to access the HTML files. The front container is a custom one, based on the official Apache container.

After you installed all requirements you have to run: 

`docker-compose build`

Now your containers are built.

`docker-compose up -d`

In this moment you have the environment ready to host the website.