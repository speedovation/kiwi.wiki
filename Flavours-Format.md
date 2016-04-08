## Sample Format

```json
 {

    "about" :
       {
            "name": "syntaxChecker",
            "title": "Validators",
            "description": "Validator For Web Developers",
            "version": "2.0.0",
        },
    
    "menu" :
        {
            "parent_menu": "menuValidators",
            "label": "Linters"
        },
        
    "commands": [
        {
            "name": "lintJs",
            "keymap": "Ctrl+Shift+h",
            "trigger_event": {
                "file_type": "",
                "signal_name": "",
                "command": "node application.js lint lint_js",
                "available_methods": "selected_text,file_path",
                "after_success_methods": "",
                "after_failure_methods": ""
            },
            "icons": { "normal_state" : ""  }
        }
    ],
    
    
    "submenu" :[
        {
            "title": "Lint JavaScript",
            "parent_menu": "menuValidators",       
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
   * type: 
    * This is file type. 
    * There are three options.
    * Extension, Regex and Standard File types
    * Extension examples .css, .js etc
    * Regex examples *.php* so it will cover *.php ,*.php5 etc
    * Standard File Type 
     * Use camelcase name 
     * Examples Css File, Php File
     * TODO will add all supported file types 
   * trigger_event
    * type: File type like Css File,Php File or file extension
    * signal: 
    * command: _example is_ @node application.js lint lint_css@
    * available_methods: _example are_ @selected_text,file_path@ 
    * after_success_methods 
    * after_failure_methods 
          

* icons: It contains icons
   * size: filename ( Full path of file relative to resources path)
* license: Opensource licenses like Apache, MIT, BSD etc
