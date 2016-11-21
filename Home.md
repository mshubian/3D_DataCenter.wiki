
===========================
Valence support Muti-PodManager
===========================


This proposal adds the ability to dynamicly manage pod manager 
in valence platform.


Problem description
===================
From the architecture level, pod manager now is locked in the config file with
low scalability. This will hinder the development and growth of valence

From the user case level, There would be some problems that we need to face,
for example:

1. Two or more datacenters with different limited that it's hard to integrate 
all the pod managers into a single one. Such as network limited, long distance, 
different assets authority and so on.

2. Users may not goot at pod managers, maybe they don't know how to 
integrate two or more pod managers into a singal one. It has a learning cost

3. Deploy more valences is not a good way to manage all the resources

4. It's not convenient to switch different pod managers.

5. Pod manager venders want to sell more pod managers and there were not only one 
verder.Users would have more pod managers before user deploy valence. If we don't support 
muti-podm management,that user may unwilling to use Valence.

If Valence could support muti-podmanager management , these problems were be fixed in time.
Also it's the earlier the better to take this into consiferation !


Proposed change
===============
Add a Database table to stor the pod managers info dynamicly as well as some public api to
let admins to do the management operations. Also this will effect other featurs like components
inventory and compose operation, they would be need to specify a exist pod manager.


Alternatives
------------
None


Data model impact
-----------------
Insert pod manager data and their releations between pod manager and components(chassis, composedNode, etc)
Pod manager database schema may be like this：

| Columns       | type         |description|
|:--------:|:-------------:|:-----|

|id | int(11) | primary key |
|name | varchar | pod manager name |
|ip | varchar | ip address |
|username | varchar | auth: username |
|password | varchar | auth: password |
|url | varchar | pod manager url |
|status | varchar | pod manager status:online/offline |
|description | varchar | decribe to pod manager |
|created_at | datetime | create time |
|updated_at | datetime | update time |



REST API impact
---------------
None

Driver API impact
-----------------
None

Nova driver impact
------------------
None

Security impact
---------------
Xclarity admin credentials will be stored unencrypted in the Ironic DB.This will
also be visible with the driver_info of the node when a node-show is issued.


Other end user impact
---------------------
None

Scalability impact
------------------
None

Performance Impact
------------------
None

Other deployer impact
---------------------
The following driver_info fields are required:
  * ``xclarity_ip_address`` - IP address of the XClarity.
  * ``xclarity_username`` - the username for the XClarity with administrator privileges.
  * ``xclarity_password`` - the password for ``xclarity_username``
  * ``xclarity_port`` - the port to be used by the XClarity.Default value is 443.


Developer impact
----------------
None

Implementation
==============
Assignee(s)
-----------
Primary assignee:
  Brian.Hu 

Other contributors:
  None

Work Items
----------
* Add XClarityDriver conforming to base.PowerInterface
* Implement XClarityPower module features

Dependencies
============
*  This feature is targeted for Lenovo Product Servers.
*  Depends on xclarityutils library.

Testing
=======
* Unit tests: Mocking Xclarity library.
* 3rd-party CI: we would like to do it but do not have available hardware at this time.

Documentation Impact
====================
The required driver_info properties need be included in the documentation to
instruct operators how to use XClarity Driver with Ironic.

References
==========
* [Xclarity Documention](http://shop.lenovo.com/us/en/systems/software/systems-management/xclarity/#tab-resources)

* [XClarity Officical WebSite](http://shop.lenovo.com/us/en/systems/software/systems-management/xclarity)


