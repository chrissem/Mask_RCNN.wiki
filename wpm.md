in Mask_RCNN

`cd samples/wpm`

edit `wpm.py` (GPU_COUNT, ...)

`CUDA_VISIBLE_DEVICES=0 python -W ignore wpm.py --dataset ../../datasets/wpm/rgb --model coco train` (only GPU0)

`CUDA_VISIBLE_DEVICES=0,1,2,3 python -W ignore wpm.py --dataset ../../datasets/wpm/rgb --model coco train` (GPU0 - GPU3)