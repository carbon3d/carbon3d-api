# AutomatePart

A part uploaded to Automate
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique identifier of the part in Automate | [optional] 
**filename** | **str** | Filename of the uploaded part | [optional] 
**group** | **str** | Group the part was uploaded with | [optional] 
**pipeline_uuid** | **str** | Automate pipeline that processes the part | [optional] 
**received_at** | **datetime** | When Carbon received the part | [optional] 
**updated_at** | **datetime** | When the part status last changed | [optional] 
**status** | [**AutomatePartStatus**](AutomatePartStatus.md) |  | [optional] 
**build_uuids** | **list[str]** | Builds in the part&#39;s build group. May include later revisions of the build that no longer contain this part. Empty until the part is placed. | [optional] 
**failure_reason** | **str** | Why processing failed, null unless the status is &#x60;failed&#x60;. One of: \&quot;Part preparation failed.\&quot;, \&quot;Build placement failed.\&quot;, \&quot;The part failed printability checks.\&quot;, \&quot;The part request was invalid.\&quot;, \&quot;The part expired before it was placed.\&quot;, \&quot;Not permitted.\&quot;, \&quot;Processing failed.\&quot; | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


