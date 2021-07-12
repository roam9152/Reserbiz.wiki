**Steps when introducing new module (Front-end)**

* Create module class model and extends with Entity class.
* Create module class form source model and extends BaseForm<> and implements IBaseFormSource<>.
* Create module DTO class.
* Create module mapper helper service and implements with IBaseDtoEntityMapper<> and IBaseEntityMapper<>.
* Create module interface filter model extends with IEntityFilter (OPTIONAL).
* Create module  filter model extends with EntityFilter and implements with the interface filter model (OPTIONAL).
* Create module pagination list interface which extends IEntityPaginationList (OPTIONAL).
* Create module pagination list class which extends the module pagination class created from the previous step (OPTIONAL).
* Create module service.