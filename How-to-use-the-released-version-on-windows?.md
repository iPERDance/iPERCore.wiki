### 1. Download the released package
[[Download]](https://download.impersonator.org/iper_windows_released.7z)[[Download(天翼云)]](https://cloud.189.cn/t/2AFRFjyqAVfi)

### 2. Usage
uncompress it and open a terminal (Powershell, Windows Terminal, etc.) in this folder:


<img width="939" alt="WX20201220-123353@2x" src="https://user-images.githubusercontent.com/9268675/102705221-f4e88d00-42bf-11eb-8911-3faabfefbefa.png">

try the following command to run a trump demo:

```
.\motion_imitate.exe --gpu_ids 0 --image_size 512  --num_source 2 `
--output_dir "./results" --assets_dir "./assets" `
--model_id   "donald_trump_2" `
--src_path "path?=./assets/samples/sources/donald_trump_2/00000.PNG,name?=donald_trump_2" `
--ref_path "path?=./assets/samples/references/akun_2.mp4,name?=akun_2,pose_fc?=300"
```
**Notice that `imags_size=512` need at least 9.8GB GPU memory.** if you are using a middle-level GPU(e.g. RTX 2060), you should change the `image_size` to 384 or 256. The following table can be used as a reference:

| image_size | preprocess | personalize | run_imitator | recommended gpu                    |
| ---------- | ---------- | ----------- | ------------ | ---------------------------------- |
| 256x256    | 3.1 GB     | 4.3 GB      | 1.1 GB       | RTX 2060 / RTX 2070                |
| 384x384    | 3.1 GB     | 7.9 GB      | 1.5 GB       | GTX 1080Ti / RTX 2080Ti / Titan Xp |
| 512x512    | 3.1 GB     | 9.8 GB      | 2 GB         | GTX 1080Ti / RTX 2080Ti / Titan Xp |
| 1024x1024  | 3.1 GB     | 20 GB       | -            | RTX Titan / P40 / V100 32G         |

### 3. Result
Once the program runs successfully, all the results will be saved in `output_dir` ("./results" in this case). 

you can change the `src_path` and `ref_path` to make videos of any person and any action you want. enjoy it :blush:!

<img width="910" alt="WX20201220-131057@2x" src="https://user-images.githubusercontent.com/9268675/102705652-d8028880-42c4-11eb-99c7-159d12a02d53.png">

