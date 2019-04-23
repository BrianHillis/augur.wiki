# Welcome to the augur group 19!


## Design Document

## Architecture Design

![](https://github.com/BrianHillis/augur/blob/master/Screen%20Shot%202019-04-22%20at%2011.17.50%20PM.png)

## ERD

![](https://github.com/BrianHillis/augur/blob/master/Screen%20Shot%202019-04-14%20at%205.07.19%20PM.png)

## DDL
% Total repo count.
select sum(repos_count) from
(select a.name, count(*) as repos_count
from projects a, repos b
where a.id = b.projects_id
group by a.id
order by a.name) a

% Just the projects and number of repos
select a.name, count(*) as repos_count
from projects a, repos b
where a.id = b.projects_id
group by a.id
order by a.name
## Link to our EC2 instance:

 http://ec2-3-17-10-157.us-east-2.compute.amazonaws.com:3333/

## Use case 1: Home Page redesign

System requirements

  - This use case requires accessing the length of the array holding each github repository link. This is done through a for loop that accesses each project in the repos array and getting the number of repositories in the project.

  - This use case also changes the style of the page to allow for overflow to display multiple projects.

Design Decisions

  - I chose to add the number of repos stat in the head of the table for easy viewing and to eliminate the repition of displaying the stat with each link

  - I chose to allow for overflow of the project cards instead of a list of projects with the number of repos stat that acted as a link to a new page that displayed all the repo links because this allowed for more information to be displayed on the current interface.

Database Usage

  - This use case did not end up needing to make any changes to the database, only access information that was already retrieved from it.

## Use case 2: Sorting the cards on the home page

  System Requirements

    - This use case requires accessing the array of projects and directly manipulating the HTML DOM

    - Additionally, this use case requires sorting and a complete re-arrangement of the home page

  Design Decisions

    - I chose to use a very simple layout with a full-width selector and a left-aligned button for the sake of simplicity and to have the smallest footprint without looking too bad

    - I chose to otherwise keep the re-arranged layout the same after a sort for the sake of consistency

  Database Usage

    - This use case did not require database access, as it relied solely on the arrays made available through Vue.js for sorting
## Use case 3:

System Requirements

    - This use case requires accessing the array of projects and directly manipulating the HTML DOM

    - Additionally, this use case requires searching and a complete re-arrangement of the home page

  Design Decisions

    - I chose to use a very simple layout with a full-width selector and a left-aligned button for the sake of simplicity and to have the smallest footprint without looking too bad

    - I chose to otherwise keep the re-arranged layout the same after a sort for the sake of consistency

  Database Usage

    - This use case did not require database access, as it relied solely on the arrays made available through Vue.js for sorting

