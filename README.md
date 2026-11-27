# CHaRL 主方法运行包

当前主代码，包含变化检测、CHaRL 匹配定位、训练、测试和可视化所需文件，不包含数据集。原项目保留，本目录为可独立运行的整理副本。文件来源、大小和 SHA256 校验见 `FILE_MANIFEST.json`。

## 主代码位置

| 内容                                 | 文件                                                      |
| ---------------------------------- | ------------------------------------------------------- |
| 变化检测网络（OrthoStrip-FPN，历史名称 ASIFPN） | `src/model.py`                                          |
| 四视角翻转 TTA                          | `src/inference.py`                                      |
| 变化检测训练、数据加载、评估                     | `train.py`                                              |
| 变化检测测试                             | `test.py`                                               |
| 变化检测可视化                            | `visualize_test.py`                                     |
| CHaRL 主定位流程（256×256 Query）         | `experiments/region_maskout_anchor/run_experiment.py`   |
| CHaRL 256×256 定位消融                 | `experiments/region_maskout_anchor/run_ablation_256.py` |
| 四数据集定位适配入口                         | `experiments/chrl_multidataset/test_localization.py`    |

变化检测采用共享 ResNet-18 编码器、K=9/K=17 横纵条带、FPN 和通道/空间注意力。定位复用变化检测编码器，融合静态区域 NCC、掩膜替换参考图深度相似度和变化锚点，使用候选级规则动态权重。定位融合无独立训练参数。

## 权重

四个数据集的 `best.pt` 分别保存在：

- LEVIR-CD：`runs/resnet18_fpn_full/best.pt`
- CDD：`runs/cdd_resnet18_fpn/best.pt`
- SYSU-CD：`runs/sysu_cd_resnet18_fpn/best.pt`
- WHU-CD：`runs/whu_cd_resnet18_fpn/best.pt`

各目录同时保留已有 TTA 指标 JSON。四个权重合计约 198 MB（十进制）。数据集仍使用原存放位置。

## 本地运行

以下命令均先进入本目录，在已有 `dl` 环境中执行。定位建议使用模块方式启动，避免 `src` 导入路径错误。

```powershell
Set-Location -LiteralPath 'H:\跨时相的变化检测局部定位\ours model'
conda activate dl
```

训练变化检测（完整训练集，早停 patience=25）：

```powershell
python train.py --data "H:\COED\dataset\SAR数据集\LEVIR-CD\archive\LEVIR CD" --out runs/new_levir_training --channels 128 --epochs 150 --batch-size 2 --workers 0 --patience 25
```

测试变化检测：

```powershell
python test.py --data "H:\COED\dataset\SAR数据集\LEVIR-CD\archive\LEVIR CD" --checkpoint runs/resnet18_fpn_full/best.pt --out outputs/change_detection/test_metrics_tta.json --batch-size 1 --workers 0 --tta
```

生成变化检测样例图：

```powershell
python visualize_test.py --data "H:\COED\dataset\SAR数据集\LEVIR-CD\archive\LEVIR CD" --checkpoint runs/resnet18_fpn_full/best.pt --out outputs/change_detection/visualizations --names test_1.png test_10.png test_100.png --tta
```

CHaRL 单例定位与可视化（256×256 Query、64 px 候选步长）：

```powershell
python -m experiments.region_maskout_anchor.run_experiment --data "H:\COED\dataset\SAR数据集\LEVIR-CD\archive\LEVIR CD" --checkpoint runs/resnet18_fpn_full/best.pt --split test --sample test_113.png --tta --out outputs/charl_256_example
```

完整 LEVIR-CD 定位测试：

```powershell
python -m experiments.region_maskout_anchor.run_experiment --data "H:\COED\dataset\SAR数据集\LEVIR-CD\archive\LEVIR CD" --checkpoint runs/resnet18_fpn_full/best.pt --split test --tta --out outputs/charl_256_test
```

256×256 位置匹配组件消融：

```powershell
python -m experiments.region_maskout_anchor.run_ablation_256 --data "H:\COED\dataset\SAR数据集\LEVIR-CD\archive\LEVIR CD" --checkpoint runs/resnet18_fpn_full/best.pt --out outputs/charl_256_ablation
```

消融入口依赖的既有 128 个查询自适应评测区域记录已一并收录到 `runs/levir_trained_grid_fusion_256_64/adaptive_tolerance_postprocess/test/per_sample.csv`。记录只用于评价和完整方法结果一致性校验。当前主定位入口自身输出严格 PCK，变化/过渡区 64 px 自适应准确率由消融入口使用统一评测记录生成。

四数据集定位入口保留原数据路径配置；其默认 Query 大小分别为 LEVIR-CD/WHU-CD 128，CDD/SYSU-CD 64，不等同于上述 LEVIR-CD 256 协议。

## 环境与范围

依赖见 `requirements.txt`。可在新环境中安装：

```powershell
conda create -n charl python=3.10 -y
conda activate charl
pip install -r requirements.txt
```

GPU 运行需安装适合机器 CUDA 驱动的 PyTorch 构建；本包不复制 Conda 环境。代码按原主项目保留，部分 checkpoint 加载函数含 Windows 路径兼容处理；迁往 Linux 前应按服务器实际环境核对路径和 checkpoint 加载方式。

本次只做文件整理、依赖及小尺寸前向检查，没有启动训练或重新评估完整数据集。

本地兼容修复：新增 src/checkpoint.py；train.py、test.py 和 visualize_test.py 使用跨平台 checkpoint 加载器。主模型和定位评分算法未修改。已在 dl 环境严格加载 LEVIR-CD 权重，并验证 64×64 小尺寸前向及主入口依赖导入通过。
