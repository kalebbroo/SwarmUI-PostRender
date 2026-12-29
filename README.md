# SwarmUI-PostRender

A [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI/) extension that adds parameters for [ProPost](https://github.com/HellerCommaA/comfyui-propost/)

Most notably, LUTs are able to be applied during an image generation. If you're not familiar with what a LUT is, a quick 10,000 ft overview: high quality photo filters.

***If the nodes are not installed in the ComfyUI backend the parameters for that node won't show up in the generate tab.***

*** Shout out to Quaggles for their excellent work on [SwarmUI-FaceTools](https://github.com/Quaggles/SwarmUI-FaceTools/tree/master) who I lifted a lot of this work from ***

## Roadmap
1. All nodes are implemented, bug fixes

## Notes
LUTs are stored in SwarmUI/Models/luts. There is no need to install luts at any other location.

## Installation

#### Automatic Install (suggested):
1. Select the extension in the Server -> Extensions tab and click 'Install'
The extension will be kept up to date when `update-(your platform)` is run
2. In the Generate tab, expand `Film Grain` and click `Install ProPost Nodes` if prompted. Restart SwarmUI when installation finishes.
3. For Depth Map Blur, also install the ControlNet preprocessors from the `ControlNet` group.

#### Manual Install (not suggested):
1. Shutdown SwarmUI
2. Open a cmd/terminal window in `SwarmUI\src\Extensions`
3. Run `git clone https://github.com/HellerCommaA/SwarmUI-PostRender.git`
4. Run `SwarmUI\update-windows.bat` to recompile SwarmUI
5. Launch SwarmUI as usual, if the ProPost nodes are installed you should see parameter groups for them in the generate tab.
6. Expand the `Film Grain` group and click `Install ProPost Nodes`. Click OK to confirm. then once the install is finished, restart SwarmUI.
7. For Depth Map Blur, also install the ControlNet preprocessors from the `ControlNet` group.

## Updating
1. Shutdown SwarmUI
2. Open a cmd/terminal window in `SwarmUI\src\Extensions\SwarmUI-PostRender`
3. Run `git pull`
4. Run `SwarmUI\update-windows.bat` to recompile SwarmUI

### Older ProPost installations

PostRender now leaves your ComfyUI node repository settings unchanged at startup. If you previously installed the original `digitaljohn/comfyui-propost` and want to switch to the version SwarmUI installs, stop SwarmUI and ComfyUI first.

1. Open a terminal in the node checkout, usually `SwarmUI/src/BuiltinExtensions/ComfyUIBackend/DLNodes/comfyui-propost`. For a separate ComfyUI installation, use its `custom_nodes/comfyui-propost` directory.
2. Run `git remote get-url origin` and `git status`. Continue only if the remote points to `digitaljohn/comfyui-propost` and the working tree is clean. Skip this step if you already use the HellerCommaA fork or maintain a custom fork.
3. Run `git remote set-url origin https://github.com/HellerCommaA/comfyui-propost.git` and then `git pull --ff-only`.
4. Restart ComfyUI and SwarmUI. The filter groups appear once the backend reports the ProPost nodes.

## Usage
Check out [ProPost](https://github.com/HellerCommaA/comfyui-propost/) for clear usage.
