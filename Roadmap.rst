=======
Roadmap
=======

Extensions
==========

* ``django-oscar-stores`` - To handle shops that have high-street stores.
  Should provide:

  - A model for a store with name, address, opening hours, photo,
    geo-coordinates
  - Integration to django-oscar dashboard for managing these stores
  - New privileges to allow a 'store-owner' role who can manage his/her own
    store.
  - A store locator page with searching ability
  - A simple store homepage

* ``django-oscar-supplychain`` - To handle complicated backends where multiple
  partners are used to fulfill the catalogue.  Should include:

  - Exchange rate management
  - 'Partner picker' functionality to determine which partner is selected for
    which product
  - Partner blacklisting
  - Dashboard control of the partner picker algorithm


For version 0.2
===============



For version 0.3
===============


Backlog features
================

* Integration layer with a auth library to enable fast integrations with
  Facebook, Google, Twitter etc

* FAQ app with model for a question, plus search and favoriting features

* Product tagging.  This would allow keywords to be assigned to a product which
  would make a keyword-driven content block possible.  Eg, a customer searches
  for 'harry potter' and a all products tagged 'potter' can appear.

* Content block click tracking

* Track all dashboard actions

* App for building help pages

* Wishlists

* Paypal integration

* Product tagging -> tag-driven merchandising
