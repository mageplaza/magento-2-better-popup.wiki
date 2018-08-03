In the module, we have provided 3 templates, but the user can add their own custom templates by following the instructions below:

* **STEP 1**: Create a custom template.
Users can create the custom template in this path: **app/code/Mageplaza/BetterPopup/view/frontend/templates/popup/template** (Note: the format must be **.html**) and add content which you want show on the popup.
Ex: I create this file: **_custom/template.html_**

* **STEP 2**: Access this path: **app/code/Mageplaza/BetterPopup/Block/Adminhtml/System/Config/Template.php**
In getOptionTemplate() function, users needs to add an element in the array. Inside:
   * **label**: The name will be displayed on configuration admin.
   * **popupHtml**: the path html content of your custom template created.
   * **successHtml**: the path html content of success template (you can also customize it similarly)
   * **background**: set background default when load template. 
   * **textColor**: set text color default when load 
   * **width**: set text width default when load template.
   * **height**: set text height default when load template. 

Ex: 
```
[ 
'label' => __('Custom Template'),
'popupHtml' => $this->_helperData->getDefaultTemplateHtemplate4/popup.html'),
'successHtml' => $this->_helperData->getDefaultTemplateHtml('success'),`
]
```


* Step 3: Save and look at the result.