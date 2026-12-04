# TMTool 修改说明（CHANGELOG）

每次代码修改必须：①递增对应程序文件头部的 `VERSION` 并在其 `CHANGELOG` 追加记录；②在本文件追加对应条目；③提交并为该版本创建 GitHub Release。

各程序内部完整变更记录见 `TMToolMan.py` / `BlackCircleRemover.py` 文件头部 `CHANGELOG`（本文件为仓库级汇总）。

## TMToolMan v3.71（2026-12-04）

修复表格转 JPG 行高未显式设置时行间距过小（用户反馈：样例 `J380-ZY·SJ·2022-Y-0271.xlsx` 「第二单元」等节标题行间距过小，不符合表格文件标准）：

- 根因：这些行在 Excel 中未显式设置行高，本应按表格文件 `sheetFormatPr` 的整表默认行高（`defaultRowHeight`）显示，本例 `defaultRowHeight = 45` 磅；但渲染代码此前对未设行高的行硬编码 15 磅（或仅按内容估算），导致「第二单元 / 第三单元 / 第四单元」等节标题行间距过小。
- 修复：行高未显式设置时优先采用表格文件默认行高（`defaultRowHeight`），无默认行高时才回退按内容估算，行高 = max(defaultRowHeight, 行数 × 14.5 磅)。
- 验证：本例 6 个未设行高的行（第二/三/四单元节标题行、两个数据行、一个空行）均由 15 磅 → 45 磅，与 Excel 显示一致，表格仍为纵向单页。

## TMToolMan v3.70（2026-11-18）

修复表格转 JPG 文字大小不一（用户反馈：样例 `J380-ZY·SJ·2022-Y-0271.xlsx` 序号 7 行「刘红旗 丁德明」上下排列文字过小）：

- 根因：该单元格值为「刘红旗\n丁德明」（两行），但该行行高未显式设置（openpyxl 读到 None），渲染时按默认 15 磅行高、两行 11 号字（约 27.5 磅）装不下，触发字号缩小逻辑一路缩到 6 号 → 文字过小且与其他单元格字号不一。
- 修复：行高未显式设置时按内容估算自动行高（Excel 默认自动行高）——按该行各单元格换行符数（\n+1）取最大行数，行高 = max(15, 行数 × 14.5 磅)。
- 验证：该行行高由 15 → 29 磅，两行 11 号字不再缩小。

## TMToolMan v3.69（2026-11-18）

JPG 转双层 PDF 新增「分件方式」复选框（用户需求）：

- 与「同时生成 OFD 文件」同一行，缺省勾选。
- 勾选（默认）= 使用 3.66 前的 PDF 目录生成方式（rel 去掉最后一级，一层子目录平铺到 PDF 根）。
- 不勾选 = 使用 3.66 的镜像子目录层级（一层子目录建同名子目录）。
- `JpgToPdfWorker` 新增 `fenjian_mode` 参数（默认 True），`process_single_directory` 按该标志切换输出目录逻辑。
- 验证：勾选一层 → 平铺 PDF 根；不勾选一层 → 建同名子目录；两层两者一致（建中间层）。

## TMToolMan v3.68（2026-11-18）

修复表格转 JPG 单页排版位置（用户反馈：内容过于集中到文件中间，应顶部留白符合 A4 标准）：

- 原单页（single_page）时 `save_page(top_align=False)` 垂直居中，内容悬在页面中间、上下留白不均。
- 改为单页也顶部对齐（`top_align=True`），`offset_y = margin_px`（顶部留 20mm 标准边距），水平仍居中。
- 验证：输出 2480×3508 @ 300DPI，顶部留白 236px（=20mm），中间列首个非白像素 y=236 恰在边距之后。

## TMToolMan v3.67（2026-11-18）

修复表格转 JPG 方向判断（用户反馈：样例 `J380-ZY·SJ·2022-Y-0269.xlsx` 7 列 17 行，应纵向 A4 却转成横向）：

- 方向选择旧逻辑「表格宽 > 高即横向」对 7 列窄表误判——实测该表宽 6.76 英寸仅比纵向 A4 内容宽 6.69 英寸多 1.8mm，却被判横向。
- 改为**默认纵向**，仅当表格过宽（纵向需缩小到不足一半、字过小）时才横向（阈值 = 纵向内容宽 × 2）。
- 单页判断旧逻辑「严格 ≤ 内容区」导致表宽略超纵向内容宽即分页，改为允许轻微缩放（缩放到 0.8 倍以内仍算单页）。
- 验证：用户样例 → 纵向单页缩放 0.99；宽表（20 列）→ 横向分页；竖表（5 列 50 行）→ 纵向单页。

## TMToolMan v3.66（2026-11-18）

修复 JPG 转双层 PDF 输出目录结构（用户反馈）：

- 选 JPG 目录（如 `D:\temp\文书\办公室`）其下有一层子目录（如 `J380-WS·2023·Y·BGS-0001`）时，旧逻辑（rel 去掉最后一级）把 PDF 平铺到 PDF 根、未建同名子目录。
- 改为镜像源目录子目录层级——含 JPG 的子目录在输出目录下建同名子目录、PDF 放其内（一层：`PDF\A\A.pdf`；两层：`PDF\A\B.pdf`），多选与普通模式行为统一。

## TMToolMan v3.65（2026-11-18）

档案馆标准目录功能整体重写（旧编码子目录解析功能作废，用户需求）：

- 目录类别分「文书目录 / 科技目录」两大类，处理前单选（科技缺省选中，文书暂禁用——模板后期提供）。
- 系统内置两个科技标准模板（`档案馆科技档案案卷级目录.xlsx` / `档案馆科技档案文件级目录.xlsx`，打包入 exe，运行从 `_MEIPASS` 定位）。
- 用户分别选择案卷级目录文件与文件级目录文件（xlsx/xlsm）。
- 字段映射填充：案卷级 11 字段映射（档号→案卷级档号、开始日期→起始时间、结束日期→终止时间、卷内文件总件数→总件数等）；文件级 14 字段映射（所属案卷档号→案卷级档号、档号→文件级档号、文件日期→日期、主题词→关键词等）；机构问题代码暂不映射（用户稍后提供）、文件编号不映射。
- 模板第 2 行为表头（去 `*` 后缀匹配）、第 3 行起填数据。
- 输出命名 = 原用户文件名 +「-档案馆案卷级目录」/「-档案馆文件级目录」；输出目录缺省 = 用户案卷级文件所在目录下「档案馆标准目录」。
- 处理日志写到输出目录（`档案馆标准目录日志_时间戳.txt`）。
- 端到端验证：案卷级 10 字段 / 文件级 13 字段全部正确映射到模板对应列。

## TMToolMan v3.64（2026-11-10）

「按目录名批量重命名」新增改名前格式化检查 + 排序（用户需求）：

- 扫描导出的文件名编号常不足 4 位（如 1.jpg/10.jpg/2.jpg），直接按字典序排序会导致 10 排在 2 前、多文件改名时序号错乱。
- 新增 `_normalize_and_sort`：对每个目录下的文件先做格式化检查——纯数字文件名不足 4 位补 0 到 4 位（1→0001、10→0010、138→0138；目标名已存在则跳过避免覆盖），再按文件名排序（补 0 后字典序 = 数值序），然后走原「单文件=目录名 / 多文件=目录名-0001 起」改名逻辑。
- 冒烟验证：1/10/2/138 → 0001/0002/0010/0138 顺序正确。

## TMToolMan v3.63（2026-11-05）

文件批量替换新增「插入式后移」（用户需求 20261105）：

- 源文件数 > 标注范围文件数时，现逻辑直接同编号覆盖会把目标原有文件冲掉——改为**复制前**先把目标中编号大于终止编号的文件整体后移（源数−范围数）位腾出位置。
- 例：源 0002/0003 两个、范围仅 0002 时，目标 0003 起每个 +1（0003→0004、0004→0005），然后 0002 原位替换、源 0003 落入空位——目标原文件全部保留。
- 后移从大到小改名避免目标名占用冲突；num_map 映射复用 v3.44 机制同步 Directory.txt；与 v3.43「删多余+前移」分支互斥共存。
- 端到端验证：源 2 个/范围 1 个/目标 4 个（0002~0005），结果 0002=新、0003=新、0004~0006=原 0003~0005 全保留。

## TMToolMan v3.62（2026-11-04）

修复客户机（程序装在中文目录如 `D:\同美图像处理工具\`）OCR 初始化永远失败的问题（20261104 客户机日志 + 本机复现证实）：

- 根因：paddle 的 C++ 层文件加载**不支持非 ASCII 路径**——中文安装目录下报「Cannot open file ...ocr_models\det\inference.pdmodel」（日志 `[:80]` 截断显示为 `...det`，此前 v3.60/v3.61 误判为模型缺失/损坏，实为文件完好但 paddle 打不开）。
- 修复：模型基路径含非 ASCII 时自动复制三组模型（约 16MB）到 `%TEMP%\tmtool_ocr_models` 纯英文目录（已存在且大小一致跳过复制）再加载，日志提示「检测到中文安装路径， 模型已复制到临时英文目录加载」。
- 本机复现验证：模拟中文 `_MEIPASS` 下配置#1 命中 + 识别 11 片段。
- 另修复：`JpgToPdfWorker` 补齐 `_MEM_WD_INTERVAL`/`_MEM_WD_COOLDOWN_RECYCLE`/`_MEM_WD_COOLDOWN_CACHE` 三个看门狗类属性别名（方法别名不携带类属性，同 v3.47 `_ocr_infer` 教训）——客户机 GPU 模式 MemWatchdog 线程 AttributeError 崩溃日志暴露（本机无 N 卡从不启动看门狗线程故 v3.45 以来未发现，看门狗在 GPU 模式一直失效）。

## TMToolMan v3.61（2026-11-02）

OCR 内置模型完整性校验升级为「存在 + 大小门槛」（v3.60 只查存在）：

- 案例（20261102 客户机）：rar 传输损坏使模型文件 0 字节/截断，`os.path.exists` 仍 True → v3.60 快速报错不触发 → paddle 实际打开报 NotFound（路径被 `[:80]` 截断显示为 `det/infer`，进一步误导）→ 落入联网下载在内网机报域名解析错误。
- 修复：`_model_ok` 校验三个文件（pdmodel/pdiparams 各 ≥100KB，pdiparams.info ≥1 字节），损坏/截断即触发 v3.60 的「内置OCR模型缺失，请补拷 `_internal\ocr_models`」明确报错。
- 单元验证：0 字节损坏拒绝 / 完整文件通过。

## TMToolMan v3.60（2026-10-30）

OCR 初始化在打包环境（frozen）检测到内置模型缺失时快速失败并给出明确修复指引（20261030 客户机案例）：

- 案例现象：客户机拷贝 8.8GB 包时 `_internal\ocr_models` 文件夹被遗漏 → paddleocr 前 3 个本地模型配置报 NotFound → 落入配置#4~7 联网下载 paddle 内置模型 → 内网客户机每个配置等超时且报 bcebos 域名解析错误，报错内容严重误导排查方向。
- 修复：frozen 且 `has_models=False` 时直接 `raise FileNotFoundError` 并日志提示「请检查 `_internal\ocr_models`（det/rec/cls 各 3 文件），从完整包补拷该文件夹」。
- 源码开发环境（脚本目录常无 ocr_models，依赖 paddle 缓存）保持原回退逻辑不受影响（验证通过）。
- 客户机当时即时的解法：从完整包补拷 `_internal\ocr_models` 文件夹（约 10MB）。

## TMToolMan v3.59（2026-10-30）

修复客户机（未装 VC++ Redistributable）运行报「Failed to execute script 'pyi_rth_multiprocessing'...No module named '_socket'」无法启动（用户反馈）：

- 根因：Python 3.12 的标准库 C 扩展（`_socket.pyd` 等）与 `python312.dll` 依赖 `vcruntime140.dll`/`msvcp140.dll`，PyInstaller onedir 默认未把这些 VC 运行库收集到 `_internal` 顶层；开发机因系统已装 VC 运行库而正常，客户机则加载 `_socket.pyd` 失败（被包装成 No module named _socket）。
- 修复：spec 显式把 PyQt5 自带的 `vcruntime140*`/`msvcp140*`（含 `_1`/`_2` 变体）5 个 DLL 打入 `_internal` 顶层——打包产物脱离 VC 运行库依赖。

## TMToolMan v3.58（2026-10-29）

修复有 N 卡的生产机 GPU 模式 OCR 报「the third-party dynamic library (cublas64_11.dll) that paddle depends on is not configured correctly」→ 降级 CPU 的问题（用户反馈）：

- 根因：v3.53b 方案 B 打包内置的 CUDA 运行库取自 nvidia-*-cu12 系（cublas64_12.dll 等），而 paddlepaddle-gpu 2.6.2 为 **CUDA 11.8 构建**，运行时按 cu118 命名找 cublas64_11.dll / cudart64_110.dll / nvrtc64_112_0.dll / cufft64_10.dll / cusparse64_11.dll——cu12 的 DLL 文件名不同，放 exe 目录再多也加载不到；cuDNN 恰因 cu11/cu12 两代同名（cudnn64_8.dll）而"看似已修复"，cublas/cusparse 等命名规则随 CUDA 大版本变化随即暴露。
- 修复：`.venv312` 补装 cu11 系运行库 pip 包（nvidia-cublas-cu11 11.11.3.6 / cuda-runtime-cu11 11.8.89 / cuda-nvrtc-cu11 / cufft-cu11 / curand-cu11 / cusolver-cu11 / cusparse-cu11，与 cu12 包同名目录共存于 `nvidia/*/bin`），spec 的 `binaries` 通配 `nvidia/*/bin/*.dll` 自动把 cu11 DLL 一并打进 exe——**exe 同时携带 cu11（paddle cu118 实际所需）与 cu12（cuDNN 8.9 来源）两套运行库**，GPU 机器免装 CUDA/cuDNN 的部署方式不变，打包体积 +约 1GB。
- 验证：开发机（无 N 卡）以 `os.add_dll_directory` 模拟 paddle 加载方式，cu11 命名的 11 个关键 DLL 全部加载成功；GPU 端到端推理需在 N 卡生产机部署后确认（预期日志"OCR使用GPU推理"且不再出现 cublas 报错）。
- 同步：主窗口初始尺寸调整为 1900×1220。

## TMToolMan v3.57（2026-10-29）

修复多选子目录模式下 PDF 全部平铺到 PDF 根、未按子目录层级生成的问题（用户反馈）：

- 多选时输出子目录改为镜像所选子目录的完整层级——所选子目录直接含图也归入该子目录名下：
  - 源 `父\A\*.jpg` → `PDF\A\A.pdf`
  - 源 `父\A\B\*.jpg` → `PDF\A\B.pdf`
  - 深层 `父\A\B\C\*.jpg` → `PDF\A\B\C.pdf`
- 全量处理（未多选）行为不变。
- 五场景路径逻辑验证全部通过。

## TMToolMan v3.56（2026-10-28）

修正「选择要处理的子目录」窗口文字颜色：v3.55 误设为白色——该对话框为浅色背景（未套深色主题 QSS 的 QDialog 默认浅底），白字反而看不清；改用深色文字 `#1F2328`（悬停纯黑），与浅色界面匹配。

## TMToolMan v3.55（2026-10-28）

修复「选择要处理的子目录」窗口目录名与背景颜色接近看不清的问题（用户反馈）：

- 子目录勾选框与空目录提示 Label 继承的全局样式下文字色与滚动区背景接近——显式设置文字颜色 `#E6EDF3`（悬停 `#FFFFFF`）确保清楚显示。

## TMToolMan v3.54（2026-10-28）

JPG 转双层 PDF 新增多子目录选择（用户需求）：

- 选择图片目录后弹出子目录勾选对话框（`SubdirPickDialog`）——列出该目录下含 JPG 的直接子目录，支持全选/全不选；勾选部分子目录则只处理所选（全选/不勾/取消 = 处理整个目录，与旧版一致）。
- `JpgToPdfWorker` 新增 `selected_subdirs` 参数，`collect_jpg_files` 在 walk 第一层剪枝到所选子目录（深层照常递归）。
- 输出目录缺省不变 = 所选子目录的上级目录（父目录）下的 PDF。
- execute 日志显示已选子目录数。

## TMToolMan v3.53（2026-10-28）

项目环境整体升级到 Python 3.12（用户需求），OCR 引擎保持 PaddleOCR（v3.52 决策）：

- 打包/开发环境从 Python 3.8+.venv 升级到 **Python 3.12+.venv312**（paddlepaddle-gpu 2.6.2 官方支持 3.8~3.12；paddleocr 2.7.0.3 + numpy 1.26.4(<2) + opencv 4.11 + PyQt5 15.11 + PyMuPDF 2.0 + pyinstaller 6.22.3）。
- `_init_ocr_locked` 注入 imgaug 空包 stub——paddleocr 的 import 链引用 imgaug（仅训练数据增强用，推理不调用），而 imgaug 0.4.0 与 Python 3.12/numpy 不兼容无法安装；老环境（3.8 装了真 imgaug）不受影响。
- 补装 six/rapidfuzz 等 paddleocr 运行依赖。
- spec 路径改指 `.venv312`。
- 验证：paddle 2.6.2 cuda 编译 True；PaddleOCR 配置#1 初始化成功；真实档案图识别 0.74s/11 片段（略快于 3.8 环境）；PyMuPDF 2.0 版本警告由 v3.48 兼容层覆盖。

## TMToolMan v3.52（2026-10-28）

**回退 OCR 引擎到 PaddleOCR，撤销 v3.46~v3.51 的 RapidOCR 切换（用户决策）**：

- 基准测试证实实际档案大图（2480×3508）场景 RapidOCR CPU 推理慢于 PaddleOCR 约 2.8~3 倍（密集文本页 rec 逐条推理是瓶颈：27s vs 9.6s；同时段交替测试排除机器状态干扰）；完整链路小样本两者持平仅因 paddle 引擎初始化 30s（RapidOCR 2s）摊不平，大批次（100+ 页/卷）时 paddle 吞吐优势 2~2.5 倍——生产速度优先故回退。
- 撤销：`_init_ocr_locked` 的 RapidOCR 分支与线程调优；`_ocr_infer` 方法及两 Worker 别名；`_ocr_engine` 属性与头部 onnxruntime 预导入；`_check_gpu_capability` 的 RapidOCR 检测与弹窗分支；GPU 勾选框隐藏。
- 保留：v3.48 fitz 弃用兼容修复（与引擎无关）；v3.45 内存看门狗等全部稳定机制。
- 打包环境回退：Python 3.8 + `.venv`（paddlepaddle-gpu 2.6.2），spec 恢复 paddle 版（ocr_models + paddle libs）。

## TMToolMan v3.51（2026-10-28）

RapidOCR 推理线程调优（实测提速约 32%，6.61s→4.49s/页）：onnxruntime 缺省单线程，按 CPU 核数显式指定 intra/inter 线程数。附完整基准测试结论（后被 v3.52 回退，数据保留于程序内 CHANGELOG）。

## TMToolMan v3.50（2026-10-28）

RapidOCR 引擎下隐藏 JPG 转双层 PDF 的两个 GPU 勾选框（「使用GPU渲染」「OCR使用GPU处理」）：

- v3.49 只是把 GPU 预检弹窗文案改友好，用户勾选后仍会弹「GPU 选项不适用」提示造成困惑（用户反馈）。
- 现检测 `rapidocr_onnxruntime` 可用时直接 hide 两个 GPU 勾选框——用户无从勾选，从根上消除弹窗。
- 老 paddle 回退环境仍显示 GPU 选项（那里真正可用）。

## TMToolMan v3.49（2026-10-28）

修复 RapidOCR 版 exe 在有 GPU 设备上勾选 GPU 选项时弹出误导性提示「paddle检测异常: No module named 'paddle'」（用户反馈）：

- v3.46 切换 RapidOCR 后，GPU 预检 `_check_gpu_capability` 仍按 paddle 流程检测（新环境无 paddle 必然报 No module named）。
- 修复：预检入口先检测 `rapidocr_onnxruntime` 可用性——可用则直接返回"当前 OCR 引擎为 RapidOCR(ONNXRuntime CPU 推理)，GPU 选项不适用——其 CPU 推理速度已很快"，不再检测 paddle（仅老 paddle 环境回退时走原流程）。
- 预检弹窗文案区分两种情况：RapidOCR 引擎显示 information「GPU 选项不适用（CPU 为该引擎正常模式，无需操作）」；老环境才显示 warning「不支持 → 降级 CPU + 安装 paddlepaddle-gpu 指引」。

## TMToolMan v3.48（2026-10-28）

消除运行时 FutureWarning「The fitz API is deprecated... Use import pymupdf instead」：

- PyMuPDF 1.24+/2.x 弃用 fitz 别名（venv312 装的是 PyMuPDF 2.0）。
- `TMToolMan.py` 模块头部统一兼容导入：`pymupdf` 优先、旧版（<=1.23）回退 `import fitz`、缺库时 `fitz=None` 各功能按原逻辑回退（仅图像 PDF/无 OFD）。
- 全文 6 处函数内 `import fitz` 清理，统一改用模块级 `fitz`。
- `ofd_writer.py` 同步改双段式兼容导入。
- 验证：`-W error::FutureWarning` 模式下导入与 `fitz.open/new_page` 均无警告，新旧环境双通过。

## TMToolMan v3.47（2026-10-28）

修复 RapidOCR 切换后 JPG 转双层 PDF 提示「OCR 仍处降级状态, 本目录仅生成图像PDF(无文本层)」无法生成双层 PDF：

- 根因：`JpgToPdfWorker` 与 `CatalogDetectWorker` 缺少 `_ocr_infer` 方法别名——`_ocr_page`（v3.46 起内部经 `self._ocr_infer` 调用双引擎统一推理入口）在两个 Worker 上执行时抛 `AttributeError`，被 `except(Exception)` 捕获后该页按无结果处理 → 首次推理探测识别 0 片段 → CPU 重建重探仍 AttributeError → `_ocr_broken=True` 降级仅图像 PDF（分件 `FileSplitWorker` 自身不受影响）。
- 修复：两个 Worker 的别名区补 `_ocr_infer = FileSplitWorker._ocr_infer`。
- 验证：服务线程完整探测链路识别出 1 片段、探测通过。

## TMToolMan v3.46（2026-10-28）

OCR 引擎切换为 RapidOCR（ONNXRuntime）并升级打包环境到 Python 3.12（用户需求：更快更稳）：

- `_init_ocr_locked` 改为双引擎——优先 `rapidocr_onnxruntime`（中文识别模型与 PP-OCR 同源、CPU 速度快数倍、无 paddle 框架依赖 → 无 CUDA 上下文/GPU 崩溃类问题从根上消失、打包体积预计 636MB 降到 ~150MB），不可用时回退原 PaddleOCR 流程（老环境兼容），引擎类型记于 `_ocr_engine`（'rapidocr'/'paddle'）。
- 新增 `_ocr_infer` 统一推理入口：RapidOCR 结果 `[[box,text,score]]` 包装为 PaddleOCR 2.x 形状，完全复用现有解析分支；`_ocr_page` 三处推理调用点统一接入。
- RapidOCR 内部用 `cv2.imread` 不支持中文路径——引擎为 rapidocr 且未传预解码数组时 `_ocr_page` 强制用 `_preload_img_arr`（PIL）预解码。
- 修复关键 DLL 冲突：Windows 上 PyQt5 先加载后 onnxruntime DLL 初始化段错误（import 阶段无声段错误退出码 139）；模块头部 PyQt5 导入之前先 `try import onnxruntime`（缺失时静默跳过不影响旧环境）。
- 服务线程/超时看门狗/内存看门狗/引擎重建/降级机制全部保留（与引擎无关）。
- 打包环境升级：Python 3.8+.venv(paddle) → Python 3.12+.venv312（rapidocr-onnxruntime 1.4.4 + onnxruntime 1.31.1 + PyQt5 15.11 + PyMuPDF 2.0 + opencv 5.0 + pyinstaller 6.22.3）。
- 实测：引擎初始化 0.63s（paddle 约 30s），2480×3508 档案大图识别 3.6s/12 片段，中文识别质量正常（置信度 0.90~1.00）。GPU 选项对 RapidOCR 无效（纯 CPU 推理），GPU 预检在无 paddle 环境自动返回不支持。

## TMToolMan v3.45（2026-10-27）

修复 GPU 模式 JPG 转双层 PDF 4 线程运行一段时间后系统崩溃且无任何提示（20261027，崩溃日志仅有启动记录、零崩溃痕迹 = 进程被系统静默终止）：

- 根因：多工作线程同时进入写 PDF 分段阶段，各持数百 MB doc 内存叠加 paddle 驻留，内存峰值在两次看门狗检查之间瞬间冲破系统余量被 OOM 终止——原看门狗只在「每 10 页」边界检查（`page_idx % 10 == 0`），4 线程时两次检查间隔可达数十秒。
- 修复：
  1. 新增内存看门狗后台 daemon 线程（仅 GPU 模式，与运行监控同时启停，每 3 秒持续监测工作集）：预警线 = min(2600MB, 物理内存×40%) → 服务线程内 empty_cache + GC（轻量，12 秒冷却）；回收线 = min(3200MB, 物理内存×52%) → 整实例重建引擎（45 秒冷却防频繁重建拖慢吞吐）。
  2. 新增 `_total_phys_mem_mb()`（GlobalMemoryStatusEx 查物理内存总量），主循环「每 10 页」检查的固定阈值同步改为按物理内存自适应（固定值在小内存机器如 8GB 上介入太晚）。
  3. GPU 多线程界面提示补充无提示退出指引（减线程或改 CPU 模式）。

## TMToolMan v3.44（2026-10-25）

补充「删多余 + 向前重编号」的 Directory.txt 同步（v3.43 补充）：

- 向前重编号时收集 `{旧编号: 新编号}` 映射 `num_map`，`_write_directory_txt` 新增 `num_map` 参数，写回 Directory.txt 前把已有记录中的旧编号映射为新编号（如 0009/0010 重命名为 0007/0008 时，Directory.txt 里的旧记录同步改为 0007/0008），避免记录指向已改名的文件。

## TMToolMan v3.43（2026-10-25）

文件批量替换新增「删多余 + 向前重编号」（用户需求）：

- 当目标目录标注的替换范围（起始文件 ~ 终止文件）文件数大于 JPG 源文件数时：
  1. 删除范围内源文件未覆盖的多余文件（编号大于源最大编号、且在范围内的）；
  2. 范围之后（编号大于终止编号）的文件向前重编号消除空档。
- 例：范围 0005~0008、源仅 0005/0006 时，删除 0007/0008，0009/0010 重命名为 0007/0008。
- `_replace_range` 增加终止编号解析（`end_num`），替换完成后按 `range_count > src_count` 触发删除与向前重编号。

## TMToolMan v3.42（2026-10-25）

修复「自动识别目录」目录终止页误判（用户反馈「终止页没有标题，终止页后面页面还是表格则误判后面的页面为终止页」）：

- 目录续页无「卷内文件目录」标题，原用 `_detect_table_rows`（仅检测是否有表格线）判断目录续页，正文中的统计表等表格页也会被误判为目录续页、导致终止页后移。
- 改为用 `_parse_catalog_by_table` 解析「序号+页号」目录表格结构判断目录续页——能解析出序号/页号行的才是目录页，正文表格（无序号/页号列）解析为空即终止。
- `CatalogDetectWorker` 补充 `_parse_catalog_by_table` / `_imwrite_cn` / `_CN_NUM` 复用别名。

## TMToolMan v3.41（2026-10-24）

修复「自动识别目录」替换终止文件错误标识为最后一个文件（用户反馈「终止目录文件没有被标识出」）：

- 原 `result['end'] = files[-1]`（最后一个文件），改为 `result['end'] = files[end_idx]`（目录终止文件 = 连续表格最后一页）——替换范围应为目录文件起止（替换起始 = 目录起始文件，替换终止 = 目录终止文件，单张目录两者相同），使【止】正确标识在目录终止文件上。

## TMToolMan v3.40（2026-10-24）

修复「自动识别目录」运行时 TypeError 导致线程静默死亡、进度对话框永久卡住：

- 根因：`_is_catalog_title` 是 `@staticmethod`，方法别名 `_is_catalog_title = FileSplitWorker._is_catalog_title` 直接赋值丢失 staticmethod 包装，`self._is_catalog_title(frags)` 调用时把 `self` 多传一参触发 `TypeError`；且 `run()` 无异常保护，线程死亡后 `finished_signal` 不发出，进度对话框永久卡住。
- 修复：① `_is_catalog_title` 改为 `staticmethod(FileSplitWorker._is_catalog_title)` 包装（与 `_imread_cn` 同款）；② `CatalogDetectWorker.run()` 整体加 try/except，任何未预期异常记录日志并仍发 `finished_signal`。

## TMToolMan v3.39（2026-10-24）

修复「自动识别目录」OCR 初始化成功后进度卡住无反馈（用户反馈）：

- `CatalogDetectWorker` 逐页 OCR 前 emit 日志（「OCR识别第X页...」），让进度对话框标签文字持续更新——原实现只在子目录处理完才更新进度条、OCR 大图 CPU 推理每页数秒，首个子目录连续 OCR 前 12 页期间标签文字停在「OCR初始化成功」不再变化，用户误以为卡死。
- OCR 调用改用 `_preload_img_arr` 预解码为 BGR ndarray 传入（复用 FileSplitWorker），避免中文路径走 `cv2.imread`（v3.26 同款对策）。
- 进度对话框初始标签明确提示「首次识别需加载 OCR 模型约 1-2 分钟」。

## TMToolMan v3.38（2026-10-24）

修复「自动识别目录」识别错误（用户反馈）：

- 目录页判定由纯表格线检测改为先用 OCR 识别「卷内文件目录」标题（复用 `FileSplitWorker._ocr_page` / `_is_catalog_title`）定位目录起始文件——原纯表格线检测对扫描质量不稳定的目录页易漏判，导致起始文件偏移到目录的下一页（如目录 0002 被漏判、起始误识别为 0003）。
- 识别范围改为「目录文件起止」：目录起始文件 = 含标题的页；目录终止文件 = 从起始页起连续表格页的最后一页（单张目录 = 起始本身），遇文字页即止。
- 自动设置替换范围改为「从目录到末页」：替换起始 = 目录起始文件，替换终止 = 最后一个文件（原为目录后正文第一页）。
- `CatalogDetectWorker` 补充完整 OCR 复用别名（`_ocr_page` / `_get_ocr` / `_init_ocr_locked` / `_is_catalog_title` / `_run_monitor_line` 等）与 `_ocr` / `_ocr_init_lock` / `_ocr_pages_since_init` 最小实例属性。

## TMToolMan v3.37（2026-10-24）

文件批量替换新增「自动识别目录」选项（默认勾选）：

- 勾选后点击「设置替换目录」打开弹窗时，自动对目标目录每个子目录的前 12 个文件（按文件名排序）从第 2 页起检测「卷内文件目录」表格页——复用 `FileSplitWorker._detect_table_rows` 的 OpenCV 横线检测，只判断「是否表格」、不识别表格内容、不调用 PaddleOCR；连续表格页即目录页，目录结束后的第一页 = 正文第一页。
- 识别结果自动填充每个子目录的起止文件（起始 = 正文第一页，终止 = 最后一个文件），用现有【起】【止】标注展示，用户可再用现有按钮手动调整。
- 识别过程用模态 `QProgressDialog` 提示进度（ApplicationModal + 禁止取消），期间用户无法操作。
- 识别失败的子目录（第 2 页非表格 / 目录覆盖到末尾）提示并保留手动设置。
- 新增 `CatalogDetectWorker(QThread)` 后台检测线程，方法别名复用 `_detect_table_rows` / `_imread_cn`。

## TMToolMan v3.36（2026-10-24）

文件批量替换改为「以源文件为准」（修复源文件多时被丢弃的问题，用户反馈 20261024）：

- 原逻辑替换数量由目标起止范围决定（`need = 起始→终止范围内文件数`），源目录文件多出范围时被截断忽略——如目标范围仅 `0002` 一个文件、而源目录有 `0002`/`0003` 两个，结果只替换 `0002`、`0003` 被丢弃。
- 现改为：从起始编号开始，源目录中编号 ≥ 起始编号的所有文件依次写入目标目录——目标目录已有同编号文件则覆盖（保留目标文件名），无则按源编号新增（补页）。
- 终止文件字段保留（UI / 数据库 / 存在性与顺序校验不变），但不再限制替换范围。
- 日志逐文件标明「起始编号严格对应 / 覆盖 / 新增」。

## TMToolMan v3.35（2026-10-23）

文件批量替换的「确认操作」弹窗取消逐行列出每个子目录起止范围的图片目录展示（原为「将按以下 N 个子目录的起止范围…\n{子目录: 起始 → 终止}…」长文本，子目录多时会撑高弹窗），只保留一句「目标目录中的现有文件将被覆盖，建议先备份。确定开始吗？」提示语；子目录范围详情仍写入处理日志、并可在设置替换目录窗口查看。

## TMToolMan v3.34（2026-10-22）

文件批量替换的校验失败提示框改简短统计，避免内容过多撑高弹窗看不见确定按钮：

- 「设置替换目录」弹窗点击「返回(保存设置)」时，不再用超长文本逐项列出所有未设置完整的子目录（子目录名较长时 QMessageBox 会被撑得很高、底部确定按钮被推出屏幕外无法点击）——改为一句「还有 N 个子目录未设置完整(左侧红色⚠项已高亮)」简短统计提示，问题项仍由左侧红色⚠列表高亮标明并自动选中首个问题子目录引导处理。
- 主页面点击「开始替换」前的完整性校验提示同步改为简短统计（「N 个未设置起止文件、M 个设置无效」），不再顿号串联/逐行列出子目录名，详情交由设置窗口左侧红色⚠列表标明。

## TMToolMan v3.33（2026-10-20）

界面按 HomeAplication 深色科技风格重做并修复布局问题：

- 整体改为深色主题（主背景 #161d31 / 侧栏 #283046 / 内容卡片 #273357 / 强调色 #3fa7ff）：无边框窗口 + 自定义标题栏（拖动 / 双击最大化 / 边缘拉伸）+ 左侧可折叠菜单栏（250↔80px 动画）+ 阴影内容卡片；修复 QStackedWidget / QTabWidget 以调色板浅灰自绘导致的内容区大片浅色块（QSS 显式透明背景）。
- 修复左侧菜单汉字显示为 `<span>` 编码的问题（QPushButton 不支持 HTML 富文本，改为图标 + 文字纯文本拼接）。
- 重构页面布局消除「控件被拉伸 / 布局偏下」：各功能页改尾部 stretch 吸收富余空间的顶部对齐布局（修复 QLayout.removeItem 制造 null 空洞导致 minimumSize 计算的段错误）；文件改名三个选项卡高度随各自内容自适应（消除选项卡底部大片空白与按钮-结果框过远问题）；文件夹命名标准化 6 字段改 3 行×2 列网格压缩高度。
- 窗口初始尺寸定为 1354×851（启动不再强制最大化），该尺寸下全部 11 个功能页无需滚动条即可完整展示。

## TMToolMan v3.32（2026-10-20）

新增系统图标并接入程序：

- 设计深蓝圆角图标：档案文件夹、白色文档、青色扫描线、金色齿轮，配色呼应主界面深蓝/蓝色调。
- 交付 `TMToolMan_icon.png`（1024×1024）、`TMToolMan_icon_256.png` 与多尺寸 `TMToolMan.ico`（16/20/24/32/48/64/128/256）。
- 主窗口与 `QApplication` 设置窗口/任务栏图标；源码运行与 PyInstaller onefile 均可从 `_MEIPASS` 或程序同目录加载。
- 打包 spec 使用 `icon=` 嵌入 EXE 图标，并将 ICO 作为数据文件随包分发，使资源管理器、任务栏、Alt+Tab 与窗口图标保持一致。

## TMToolMan v3.31（2026-10-19）

替换目录设置窗口的预览图支持缩放：

- 右侧 JPG 预览改为可缩放视图：**鼠标滚轮向上放大、向下缩小**（以光标位置为缩放中心，范围 5%~2000%），按住左键拖动可平移查看局部。
- 预览区下方实时显示当前缩放百分比，并提供「适应窗口」按钮；切换文件或点击该按钮时自动恢复适应窗口。
- 切换子目录/文件时自动重置缩放，避免沿用上一张图的倍率。
- 预览解码上限 4096px，放大后保留足够细节，同时控制内存占用。

## TMToolMan v3.30（2026-10-19）

文件批量替换改为按目标目录下每个子目录分别设定起止范围：

- 「起始文件名」改为「替换目录列表」只读多行框，点击框或「设置替换目录」按钮打开设置窗口。
- 设置窗口左侧列出目标目录下包含 JPG 的子目录（绿色 ✓ = 已设置完整，红色 ⚠ 加粗 = 未设置完整），右侧显示所选子目录的全部 JPG 文件列表与大图预览；顶部实时显示当前子目录的起始/终止目录文件及「已设置 X / Y 个目录」。
- 提供「设为起始目录文件」「设为终止目录文件」按钮；起始文件必须为「基础名-四位编号」，终止文件不得小于起始文件（可相同）；范围在文件列表中标注【起】【止】并以底色区分。
- 点击「返回」校验每个子目录均已设置有效的起止文件，不完整时标明问题项、阻止关闭并选中首个问题子目录。
- 设置按目标目录（绝对路径归一化）保存到程序目录 SQLite 数据库 `file_replace_ranges.db`（表 `replace_ranges`），下次选择同一目标目录自动载入。
- 主程序按每个子目录的起止范围替换：起始文件编号须与 JPG 源目录中同名基础名的文件编号严格对应；编号 ≥ 起始编号的源文件数不足时该子目录报错、不替换并写入处理日志；多余源文件忽略；替换后更新 `Directory.txt`。
- 设置窗口在已选择 JPG 源目录时提前提示源文件缺失/不足（不阻断保存，处理时仍严格校验）。

## TMToolMan v3.29（2026-10-19）

文件批量替换的「起始文件名」改为预览选择：

- 点击起始文件名输入框或「预览选择」按钮，打开新窗口以预览方式显示 JPG 源目录（含子目录）下的所有 JPG 文件。
- 支持左右箭头按钮、键盘 ←/→（按住可连续翻页）、Home/End 跳首尾、PageUp/PageDown 跳转 10 页。
- 找到起始页后点击「确认选择」，自动回填该页文件名并解析末尾四位编号，按原有规则交给主程序处理；输入框改为只读，避免手输编号。
- JPG 源目录变更时自动清空已选起始文件，防止沿用旧目录的选择；文件名不含「基础名-四位编号」时禁止确认并提示。

## TMToolMan v3.28（2026-09-28）

用户确认 20260928 场景中成串『Windows fatal exception: access violation』**伴随程序异常退出**（系统级崩溃）——修正 v3.27 的绝对化表述并加固：

- **修正误导文案**：崩溃日志备注与 GPU 模式界面提示改为分级表述——偶发单行 = 显卡驱动内部已自行处理的异常探测，程序未受影响；**成串出现 = GPU 驱动/显存状态恶化征兆，程序可能在此时点前后 access violation 崩溃退出**，建议停止本批改用 CPU 模式完成并反馈崩溃日志与 run_monitor 采样。
- **新增 `_drop_ocr_safe()`（跨线程析构加固）**：`_rebuild_ocr_cpu` / `_reprobe_ocr` 原先在工作线程直接 `self._ocr = None`，GPU predictor 的 C++ 析构（含 CUDA 上下文 teardown）可能在非创建线程执行——跨线程 teardown 是 access violation 的已知诱因。现一律提交到 OCR 服务线程（= 创建线程）内 GC 析构；服务线程挂死/超时时把实例钉入 `_ocr_orphans` 孤儿列表永不在其他线程析构（按次泄漏，每轮运行至多数个实例，以可承受泄漏换取不崩溃）。
- 待证：需完整崩溃日志（成串提示行后若有 `Current thread` 堆栈即崩溃点）与该批次 `run_monitor_时间戳.txt` 精确定位；若 GPU 路径仍崩，下一步实施 **OCR 子进程隔离**（推理崩溃只损失子进程，父进程自动重启/降级）。

## TMToolMan v3.27（2026-09-28）

GPU 模式 JPG 转双层 PDF 长时间处理大文件（单线程 + 单文件 100+ 页）生成十几个 PDF 后出现成串『Windows fatal exception: access violation』单行提示的排查与削减：

- **分段边界 GPU 缓存释放（empty_cache）由每分段一次改为每 6 分段一次**——大文件时自适应 CHUNK=8 页，原逻辑单个百页文件要空转十余次「全量归还驱动 → 重新申请」循环，十几个文件后驱动侧显存碎片化；auto_growth 分配器复用自留池空闲块本就是抗碎片行为。目录结束处仍无条件释放，200 页引擎例行重建也会释放。
- **GPU 模式新增每 5 个目录整实例重建 OCR 引擎**（`_svc_recycle_engine`，服务线程内丢弃 + GC + empty_cache，下次 OCR 懒重建）——与 200 页页数阈值互补（大文件目录凑满 200 页前碎片已累积），实例级销毁重建是唯一能彻底归还驱动侧资源的显存整理方式。
- **运行监控采样改用 NVML 读全卡显存**（nvml.dll 句柄模块级缓存），不再从监控线程并发调用 paddle CUDA API（`memory_allocated` 等），消除与 OCR 服务线程推理的并发驱动入口。
- **顺带修复 NVML 路径栈越界隐患**：原给 `nvmlDeviceGetMemoryInfo` 传两个独立 `c_ulonglong`（共 16 字节且不保证相邻），而驱动要写整个 `nvmlMemory_t`（≥24 字节）结构体——改为分配带余量的结构体缓冲。
- 启动时崩溃日志写入说明性备注、GPU 模式启动时界面日志提示。

## TMToolMan v3.26（2026-09-10）

修复 GPU 模式 JPG 转双层 PDF 段错误崩溃（崩溃日志 20260910：OCR 服务线程在 paddleocr `img_decode` 内部 `np.frombuffer → cv2.imdecode` 发生 access violation，GPU 模式 4 工作线程运行中）：各工作线程调用 OCR 前用 PIL 预解码图像为 BGR 连续 ndarray（`np.array` 拷贝 + `ascontiguousarray`，非 `np.asarray` 共享内存），服务线程内完全不再执行文件读取与 `cv2.imdecode`（崩溃点移出）；首次探测 / 复探 / CPU 重探测三处探测图同样预解码；预解码失败回退原路径模式。

## 仓库变更（2026-09-28）

- 新增项目 `README.md`：工具一览、主程序 11 功能页说明、图像质检工具介绍、目录结构、依赖与打包说明（fa060e3）。
- 新增本 `CHANGELOG.md` 作为仓库级修改说明汇总。
