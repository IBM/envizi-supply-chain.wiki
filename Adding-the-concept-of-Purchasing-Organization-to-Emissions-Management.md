**_(1) As an Envizi-SCI user, I want to be able to see my emissions by Purchasing Organization in addition to the Suppler, Category, Location, and Source country views._**

**_(2) As an Envizi-SCI user, I want to be able to filter my Emissions Management dashboard by Purchasing Organization._**

Some companies may choose to model their purchased goods and services data with internal Purchasing Organization information to represent a one-or-more level hierarchy of internal subsidiaries or organizations.  This tutorial will show you how this can be accomplished, by extending the existing LightTree demo data set and making modifications to the Emissions Management dashboard.

** Part 1 - Prepare data

To enable a purchasing organization, we need to prepare data in 3 steps:

1. Define the  Create the orga order.buyer will be modeled as an operational organization at the lowest level of granularity (a purchasing code for example)
The fine-grained organizations can then have several levels of category / catalog attributes which can be selected
The concept here is very similar to the 4 catalog codes currently on product
