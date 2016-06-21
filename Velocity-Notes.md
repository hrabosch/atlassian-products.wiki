## Sample
`## @param MYNAME:title=MY TITLE|type=MY TYPE|desc=MY DESCRIPTION|required=true|multiple=true|default=MY DEFAULT VALUE|option-showXYZInPlaceholder=true`
## Attributes table
| Attribute name | Description | Required / Recommended / Optional |
| --- | --- | --- |
| (an unnamed, first attribute) | A unique name for the parameter. The parameter name is the first attribute in the list. The name attribute itself does not have a name. See the section on name below. | Required |
| title | The parameter title will appear in the macro browser. If you do not specify a title, Confluence will use the parameter name. | Recommended |
| type | The field type for the parameter. See the section on type below. | Recommended |
| desc | The parameter description will appear in the macro browser. | Optional|
required | Specifies whether the user must enter information for this parameter. Defaults to false. | Optional |
| multiple | Specifies whether the parameter accepts multiple values. Defaults to false. | Optional |
| default | The default value for the parameter. | Optional |
## List of types
| Parameter type | Description |
| --- | --- |
| boolean | Displays a checkbox to the user and passes the value 'true' or 'false' to the macro as a string. |
| enum | Offers a list of values for selection. You can specify the values to appear in a dropdown in the macro browser. |
| string | A text field. This is the default type. |
| confluence-content | Offers a control allowing the user to search for a page or blog post. |
| username | Search for user. |
| spacekey | Offers a list of spaces for selection. Passes the space key to the macro. |
| date | Confluence accepts this type, but currently treats it in the same way as 'string'. |
| int | Confluence accepts this type, but treats it in the same way as 'string'. |
| percentage | Confluence accepts this type, but treats it in the same way as 'string'. |

## Aviable objects
$action; $i18n; $dateFormatter; $req; $baseUrl; $res; $settingsManager; $generalUtil; $action.remoteUser; $remoteUser; $userAccessor; $permissionHelper; $attachmentManager; $spaceManager