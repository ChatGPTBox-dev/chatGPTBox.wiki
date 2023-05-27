# After installation, you must refresh the page or restart the browser

## Basic Usage

[Install](https://github.com/josStorer/chatGPTBox/wiki/Install) this extension and click on the extension icon, you will see the setting panel, it is recommended to create an API key

<img width=350 src="https://user-images.githubusercontent.com/13366013/225511313-fe7f12a4-5c0b-4c00-9f34-7cf1af656367.png"/>

### `Right click` -> `ChatGPTBox` to call up the chat box

<img width=350 src="https://user-images.githubusercontent.com/13366013/225531057-948eee2a-fb15-4f10-aa8d-f20e90c61e1b.png"/>

## Custom Site

A better example: https://github.com/josStorer/chatGPTBox/issues/351#issuecomment-1552952771

1. Open `Advanced` Panel and scroll down.
2. Set `Custom Site Regex` to match your website. e.g. arxiv
3. Set `Input Query`, `Append Query`, `Prepend Query` to meet [document.querySelector](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
4. Example

   <img width=350 src="https://user-images.githubusercontent.com/13366013/226227027-7e67eb23-ea1a-4ad9-ba2b-e2a9b6392530.png"/>

5. As an example, open https://arxiv.org/
6. `Ask ChatGPT` should display

   ![image](https://user-images.githubusercontent.com/13366013/226227199-0e7e57ed-1b19-4a73-ae30-a6769f3fa823.png)

## Others

### Want to disable selection tools?

Uncheck all items in the `SelectionTools` Setting, it will stop creating SelectionTools

### Want to disable siteAdapters?

Uncheck all items in the `SiteAdapters` Setting

### Want to disable search engine support?

Enable `Only use Custom Site Regex for website matching, ignore built-in rules` in `Advanced` Setting, and set `Custom Site Regex` to `match nothing`

### Only need right-click menu?

Just do the above three steps

<img width=350 src="https://user-images.githubusercontent.com/13366013/225513042-c3473854-ce50-48d1-9bfd-b7446d55f571.png"/>

### Call up the chat box by right-clicking on the blank space, then clicking `ChatGPTBox` of the menu

### Customize your reverse proxy in `Advanced` Panel

<img width=350 src="https://user-images.githubusercontent.com/13366013/225512706-b110def9-18c4-41d9-a422-bab58962f921.png"/>


