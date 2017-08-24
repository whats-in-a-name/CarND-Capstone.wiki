# CarND Capstone Project

This is the main page to the CarND Capstone Project wiki. It contains basic information on the project team and instructions on environment setup and how to manage the repository.

## Team Members

<table>
  <tr>
    <th>Name</th>
    <th>Role / Responsibility</th>
  </tr>
  <tr>
    <td>Helio Perroni Filho</td>
    <td>Team Leader</td>
  </tr>
  <tr>
    <td>Ian Zhang</td>
    <td>Drive-By-Wire (DBW)</td>
  </tr>
  <tr>
    <td>Lucas Souza</td>
    <td>Traffic Sign Detector</td>
  </tr>
  <tr>
    <td>Shay Koren</td>
    <td>Waypoint Updater</td>
  </tr>
  <tr>
    <td>Yong Zhang</td>
    <td>Documentation and Integration Tests</td>
  </tr>
</table>

## Environment Setup

There are at least three ways to setup a ROS development setup:

1. Download the [VM image](https://classroom.udacity.com/nanodegrees/nd013/parts/6047fe34-d93c-4f50-8336-b70ef10cb4b2/modules/e1a23b06-329a-4684-a717-ad476f0d8dff/lessons/7e3627d7-14f7-4a33-9dbf-75c98a6e411b/concepts/8c742938-8436-4d3d-9939-31e40284e7a6) provided by Udacity;
2. [Install](http://wiki.ros.org/ROS/Installation) the ROS packages directly on your system;
3. Download a [Docker image](http://wiki.ros.org/docker/Tutorials/Docker) containing a pre-configured ROS environment.

For the last choice there's the additional option of using [DOKKA](https://github.com/xperroni/dokka/blob/master/docs/ROS.md) to integrate running containers to the host environment, so the ROS toolchain can be used alongside IDE's and other tools installed on the host OS.

## Repository Management

When pulling commits from the remote repository, prefer to use the command below:

    git pull --rebase origin master

This will pull new remote commits into the local repository, placing not-yet-pushed local commits after them. See [here](http://gitready.com/advanced/2009/02/11/pull-with-rebase.html) for details.

When committing changes remember to sign them off with the `-s` option, that is:

    git commit -s

Always add a commit message with the following format:

    <bugfix / feature>: <short description>
    
    <extendded description>

An example feature addition commit message:

    feature: Running ROS images

    A tutorial and example configuration files were added showing how ROS
    Docker images can be used with DOKKA.

    Signed-off-by: Helio Perroni Filho <mail@xperroni.me>

An example bug fix commit message:

    bugfix: Image names with '/' character

    A bug was found where images with names containing the '/' character
    couldn't be properly instantiated. Fixed.

    Signed-off-by: Helio Perroni Filho <mail@xperroni.me>

## Handling Bugs

While there is an assigned integration tester to the project, anyone can report bugs as they find them. Be sure to report bugs through the [Issues](https://github.com/whats-in-a-name/CarND-Capstone/issues) page, assigning both the integration tester and the member responsible for the defective module.