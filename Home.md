# Overview

## Motivation

The main purpose of the metadata security management tool is to simplify the process of modifying and validating an existing configuration file,
or seamlessly starting a new one from scratch. The purpose for creating the tool is the lack of an existing tool for the niche of metadata security
configuration in Reltio. The major benefit of the system is that it provides a nice-looking graphical interface to work with the configuration, that is
making the work easier for both the developers and the business user that is going to define the rules to be implemented. With the app, you can
check for the permissions of a certain user role at a glance. Furthermore, the tool removes the tedious work of modifying a JSON file directly by
replacing it with various filters, checkboxes, and drop-downs to easily work with.

## Tech Stack

The metadata security management (MSM) tool is built using the React.js library as a front-end technology. There is no back-end server, which
means the tool is working with the configuration in a serverless manner - it lives on the browser and no data is stored on a third-party server.
Getting Started
To get started, a user should simply upload an L3 or Metadata security config file. Additionally, if the user is new to the app, there is an option to
test it which allows you to quickly get a grasp of how the system works.