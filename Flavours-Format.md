## Sample Format

```json
 {
    "name": "syntaxChecker",
    "title": "Validators",
    "description": "Validator For Web Developers",
    "version": "2.0.0",
    "parentMenu": "menuValidators",
    "menuName": "Linters",
    "actions": [
        {
            "name": "lintJs",
            "title": "Lint JavaScript",
            "parentMenu": "menuValidators",
            "shortcutKeys": "Ctrl+Shift+h",
            "click_event": {
                "type": "",
                "signal": "",
                "command": "node application.js lint lint_js",
                "available_methods": "selected_text,file_path",
                "after_success_methods": "",
                "after_failure_methods": ""
            },
            "icons": {}
        },
        {
            "name": "lintCSS",
            "title": "Lint CSS",
            "parentMenu": "menuValidators",
            "shortcutKeys": "Ctrl+Shift+h",
            "click_event": {
                "type": "",
                "signal": "",
                "command": "node application.js lint lint_css",
                "available_methods": "selected_text,file_path",
                "after_success_methods": "",
                "after_failure_methods": ""
            },
            "icons": {}
        }    
    ],
    "events": {
        "register_event_type": [
            {
                "type": "Javascript File",
                "signal": "on_text_changed",
                "command": "node application.js lint lint_js",
                "available_methods": "selected_text,file_path",
                "after_success_methods": "",
                "after_failure_methods": ""
            },
            {
                "type": "Css File",
                "signal": "on_text_changed",
                "command": "node application.js lint lint_css",
                "available_methods": "selected_text,file_path",
                "after_success_methods": "",
                "after_failure_methods": ""            
            }
        ]
    },
    "icons": {
        "128": "jsonlint-logo.png"
    },
    "license": "Apache License 2.0"
}
```

## Explaining above terms

* name : Plugin name
* title : Plugin title
* description : Plugin description must be brief
* version: Plugin version
* parentMenu: Should be "menuNode" if plugin is in Node

 * menuName: Plugin menu name which comes flavours menu.
It will add action if we have single action inside actions else it will add menu with all action under that menu.
  *  actions:
   * name: functionname in Node file which be called on this action
   * title: Internal title
   * parentMenu: menuNode is default and should be mention in file.
   * shortcutKeys: Shortcut keys for this action
   * type: Node if lang is Node
   * click_event
    * type: File type like Css File,Php File or file extension
    * signal: 
    * command: _example is_ @node application.js lint lint_css@
    * available_methods: _example are_ @selected_text,file_path@ 
    * after_success_methods 
    * after_failure_methods 
          

* icons: It contains icons
   * size: filename ( Full path of file relative to resources path)
* license: Opensource licenses like Apache, MIT, BSD etc