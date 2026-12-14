# ComfyUI-WozNodes

Custom [ComfyUI](https://github.com/comfyanonymous/ComfyUI) nodes for building, editing and combining image batches, mainly for image-to-video and frame-based workflows.

## Nodes

All nodes appear under **woz/Image/Batch**, except Advanced Batch Creator, which is under **utils/batching**.

| Node | What it does |
|---|---|
| **Create Image Batch** | Builds a batch of a given width, height and size from scratch. It has an interactive grid editor in the node, written in JavaScript, for placing images into batch slots. |
| **Trim Image Batch** | Keeps only the frames between a start and end index. |
| **Select Image Batch by Mask** | Builds a new batch by choosing, frame by frame, between two batches (A or B) based on a mask batch and a threshold. |
| **Advanced Batch Creator** | Places up to 6 images or batches at chosen frame positions in a batch of fixed length, with repeat counts. It also outputs a matching mask batch, and fills empty frames with neutral grey. |

## Installation

Clone into your ComfyUI `custom_nodes` folder and restart ComfyUI:

```
cd ComfyUI/custom_nodes
git clone https://github.com/WozStudios/ComfyUI-WozNodes.git
```

The nodes use the libraries that ComfyUI already installs (PyTorch, NumPy, Pillow).

## Credits

Advanced Batch Creator (`image_batcher_by_indexz.py`) comes from [ImageBatcherByIndexProV2](https://huggingface.co/Stkzzzz222/remixXL/blob/main/image_batcher_by_indexz.py) by Stkzzzz222.

## License

MIT
