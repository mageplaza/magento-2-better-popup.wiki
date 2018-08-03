In this module, we have provided 3 templates; however, users can add their own custom templates by following the instructions below:

* **STEP 1**: Create a custom template.

Users can create the custom template in this path: **app/code/Mageplaza/BetterPopup/view/frontend/templates/popup/template** (Note: the format must be **.html**) and add the content that you want to show on the popup.
Ex: I create this file: **_custom/template.html_**

* **STEP 2**: Access this path: **app/code/Mageplaza/BetterPopup/Block/Adminhtml/System/Config/Template.php**. 
In get OptionTemplate() function, users need to add an element in the array. Inside:
   * **label**: The name will be displayed in the configuration admin.
   * **popupHtml**: The path of your custom template is created.
   * **successHtml**: The path of success template (you can also customize it similarly)
   * **background**: Set the default background when loading the template. 
   * **textColor**: Set the default text color when loading the template.
   * **width**: Set the default text width when loading the template.
   * **height**: Set the default text height when loading the template. 

Ex: 
```
[ 
'label' => __('Custom Template'),
'popupHtml' => $this->_helperData->getDefaultTemplateHtemplate4/popup.html'),
'successHtml' => $this->_helperData->getDefaultTemplateHtml('success'),`
]
```


* Step 3: Save and view the result.