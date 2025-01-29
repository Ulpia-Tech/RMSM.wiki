The configuration can be validated by pressing the “Validate Permissions“ button. If after the validation is run any errors are found they are shown in a list above the filters at the top of the screen.

![image](https://github.com/user-attachments/assets/329cc454-7799-4f79-9ecc-8b3f39f9cf31)

The error list can be toggled by clicking the message at the top. If you wish to completely remove the errors you can click the “Clear all“ button. The validation is purely informative and will not prevent you from downloading your configuration file.

![image](https://github.com/user-attachments/assets/2a9b20ce-32bd-400e-9800-eef290f21b16)

## Explaining the errors

The first part of the error message shows where the error occurred - the attribute is shown first followed by the role. The second part describes the type of error:

- **{action} requires the parent has {action} **- this error message appears when the direct parent of an object forbids an action, that is allowed in the object. For example, if you give permission to Create an entitiyType/Individual/firstName, but not to entityType/Individual. To fix this error either remove the action from the permissions of the child object or add it to the permissions of the parent.

- **{action} requires {required actions}** - some actions require other permissions to be given to function properly (for example the Create action required both the Read and Update actions to be allowed). This error message signals that there is an action that is missing its prerequisites and will not function properly.

In both of the cases described above if a configuration contains such errors, it will still be accepted by Reltio without throwing an error or a warning but will lead to unexpected behavior. The actions will throw an error saying they are missing permissions even though they have been given.