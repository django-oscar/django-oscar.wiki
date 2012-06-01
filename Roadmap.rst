=======
Roadmap
=======

Core Oscar
==========

Items on the roadmap are subject to changing with Tangent's priorities.

0.3
---

* Rewrite of search app to use Solr and probably not Haystack.
* Much better support for variant products which aren't handled very well at the
  moment.
* Dashboard issue management
* Tracking all dashboard actions
* Better support for role-based permissions
* Category management
* Support for more sophisticated promotions, eg tabbed promotions and countdowns

Backlog
-------

* Interactive help section with model-based FAQ

* Product tagging.  This would allow keywords to be assigned to a product which
  would make a keyword-driven content block possible.  Eg, a customer searches
  for 'harry potter' and a all products tagged 'potter' can appear.

* Content block click tracking

* Wishlists

* i18n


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

