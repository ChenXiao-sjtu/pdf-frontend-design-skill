---
name: pdf-frontend-design
description: 根据 PDF 需求文档生成有设计质量、可运行的前端原型 HTML/CSS/JS。用户提供 .pdf 形式的 PRD、产品需求文档、业务需求文档、功能规格、UX 规格、线框说明、功能简报、报告、手册或技术规格，并要求 Codex 基于这些需求生成前端原型、HTML mockup、产品界面、仪表盘、管理后台、Web App 页面、可点击原型或设计稿时使用本 skill。本 skill 把 PDF 作为需求来源，用于产品理解、UX 综合和前端设计；除非用户明确要求，否则不要把它当作机械的 PDF 页面转 HTML 工具。
---

# PDF 需求文档前端原型设计指南

## 概览

本指南覆盖从 PDF 需求文档中提取信息、理解产品需求，并创建有设计质量、产品级前端原型 HTML 的核心流程。高级 PDF 功能、JavaScript 库和详细示例见 `reference.md`。如果源 PDF 是可填写或不可填写表单，且表单字段与原型有关，读取 `forms.md` 并遵循其中说明。

用户会提供 PDF 需求材料和前端需求，例如页面、Web 应用、仪表盘、管理后台、移动端风格 Web 原型、可点击原型、HTML artifact 或界面设计。用户可能会补充产品背景、用户角色、业务场景、平台、技术约束、保真度要求或业务目标。

**重要**：默认不要把任务理解为“把 PDF 转成 HTML”。应把 PDF 当作需求来源，提取角色、场景、功能需求、信息架构、页面流程、数据字段、业务规则、约束、边界情况和视觉线索，然后设计并实现一个前端原型 HTML 体验。

## 工作流程

1. 先检查 PDF 需求文档。
   - 判断 PDF 属于 PRD、业务需求、功能规格、UX 规格、技术规格、研究报告、手册、分析报告还是品牌文档。
   - 识别产品名称、目标用户、用户角色、业务场景、模块、页面、流程、功能列表、权限、数据实体、表单、表格、图表、校验规则、状态、错误情况和约束。
   - 留意材料中的设计线索：字体、颜色、语气、图示、截图、线框图、图标、页面节奏和视觉层级。

2. 提取需求理解。
   - 使用 `pdfplumber` 提取文本、表格、数据、标签和结构化内容。
   - 使用 `pypdf` 获取元数据、页数、表单字段和基础 PDF 结构。
   - 对扫描版 PDF，先做 OCR，再推理需求内容。
   - 当原始图示、图表、线框图、产品截图、Logo 或视觉参考对原型设计有用时，提取图片或渲染页面截图。

3. 综合前端原型策略。
   - 定义原型范围：落地页、仪表盘、管理后台、产品工作流、多页面应用、移动 Web 流程、表单流程、数据表界面或交互式功能演示。
   - 创建 Web 原生的信息架构：导航、页面地图、主要区域、组件层级、交互模型和关键状态。
   - 保留 PDF 中的事实和约束，但为了可用的前端原型重新组织内容，不要机械跟随 PDF 页序。
   - 把需求文本转化成 UI 决策：页面、组件、字段、空状态、加载状态、成功状态、错误状态、权限和样例数据。

4. 确定一个大胆且明确的审美方向。
   - 匹配 PDF 需求所暗示的产品、市场和受众。
   - 使用源材料中的品牌线索，同时用有意图的字体、颜色、动效、构图和视觉细节提升前端体验。
   - 如果 PDF 本身视觉薄弱，不要复制它的弱点；设计一个更强的方案，但仍忠实于产品和需求。

5. 实现可运行的前端代码。
   - 使用语义化 HTML、CSS 变量、响应式布局、可访问文本和结构清晰的原型区块。
   - 当 JavaScript 能提升原型保真度时再使用，例如标签页、抽屉、弹窗、筛选、表格排序、表单校验、多步骤流程、导航、图表、折叠面板或模拟状态变化。
   - 优先使用真实文本和 Web 原生布局，不要用页面截图替代原型；只有原始艺术图、图示、扫描件、产品截图或品牌资产必须保留时才使用图片。

6. 对照 PDF 需求验证。
   - 确认页面、流程、字段、规则、约束和交互都能从源 PDF 中找到依据。
   - 检查结果是否像一个前端原型设计，而不是逐页 PDF 转 HTML。
   - 检查移动端和桌面端表现。
   - 验证表格、图表、表单、权限、空状态、错误状态、关键证据和行动入口。

## 快速开始

提取文本和页数：

```python
from pypdf import PdfReader

reader = PdfReader("requirements.pdf")
print(f"Pages: {len(reader.pages)}")

text = ""
for page in reader.pages:
    text += page.extract_text()
```

按布局提取文本和表格：

```python
import pdfplumber

with pdfplumber.open("requirements.pdf") as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        tables = page.extract_tables()
        print(page.width, page.height, text, tables)
```

当需求图示、截图、线框图或品牌线索重要时，渲染 PDF 页面作为视觉参考：

```bash
python scripts/convert_pdf_to_images.py requirements.pdf ./page-renders
```

## PDF 处理

### pypdf - 基础操作

使用 `pypdf` 获取页数、元数据、表单字段、页面旋转检查和简单文档结构。

```python
from pypdf import PdfReader

reader = PdfReader("requirements.pdf")
meta = reader.metadata
print(f"Title: {meta.title}")
print(f"Author: {meta.author}")
print(f"Creator: {meta.creator}")
```

### pdfplumber - 文本和表格提取

当前端原型需要准确的源文本、需求表格、数据字典、表单字段、线条检测或图示与表单的大致坐标时，使用 `pdfplumber`。

```python
import pandas as pd
import pdfplumber

with pdfplumber.open("requirements.pdf") as pdf:
    all_tables = []
    for page in pdf.pages:
        for table in page.extract_tables():
            if table:
                all_tables.append(pd.DataFrame(table[1:], columns=table[0]))

if all_tables:
    combined_df = pd.concat(all_tables, ignore_index=True)
```

### 扫描版 PDF

对于扫描版 PDF，先把页面转换为图片并逐页 OCR，再编写 HTML。渲染页面可作为视觉参考，OCR 文本用于提取需求。

```python
# Requires: pip install pytesseract pdf2image
import pytesseract
from pdf2image import convert_from_path

images = convert_from_path("requirements.pdf")
text = ""
for i, image in enumerate(images):
    text += f"Page {i+1}:\n"
    text += pytesseract.image_to_string(image)
    text += "\n\n"
```

## 设计思考

编码前，先理解产品和原型上下文，并确定一个大胆的审美方向：

- **目的**：这个界面解决什么问题？谁会使用它？
- **气质**：选择一个鲜明方向，例如极简克制、极繁混沌、复古未来、自然有机、奢华精致、玩具感、编辑部杂志风、粗粝野兽派、装饰艺术几何、柔和粉彩、工业实用等。可以用这些作为灵感，但设计必须服务于真实的产品方向。
- **约束**：技术要求，例如框架、性能、可访问性、需求准确性、目标设备，以及是否有 PDF 章节必须精确保留。
- **差异化**：什么会让这个原型令人记住？用户看完后会记住哪一个点？

**关键**：选择清晰的概念方向并精准执行。大胆的极繁主义和克制的精致极简都可行，关键是意图明确，而不是强度本身。

实现的代码应当：

- 达到产品级并且功能可用
- 视觉上有冲击力且令人记住
- 拥有清晰一致的审美观点
- 在每个细节上经过打磨
- 忠实于 PDF 中的需求、流程、数据和约束

## 前端审美准则

重点关注：

- **字体**：选择美观、独特、有个性的字体。避免 Arial、Inter 等泛用字体；应选择能提升前端审美的字体，有意使用出人意料且有性格的字体组合。可用醒目的展示字体搭配精致的正文字体。
- **颜色与主题**：坚持一个统一的审美方向。使用 CSS 变量保证一致性。主导色加锐利强调色通常强于谨慎、平均分配的配色。
- **动效**：使用动画和微交互增强体验。HTML 优先使用 CSS-only 方案。优先设计一次编排良好的页面加载和错峰出现，而不是堆砌零散微交互。
- **空间构图**：使用非预期布局、不对称、叠压、斜向流动、打破网格的元素、充足留白或可控的信息密度。
- **背景与视觉细节**：创造氛围和深度，不要默认使用纯色背景。加入与 PDF 和整体审美匹配的质感、图案、层次、阴影、边框、渐变或颗粒感。

不要使用泛化的 AI 审美，例如过度使用的字体、陈词滥调的配色、可预测布局和组件模式、缺少场景个性的模板化设计。应进行有创造力的解释，做出看起来真正为该产品、PDF 需求和受众定制的选择。

**重要**：让实现复杂度匹配审美愿景。极繁设计需要更丰富的代码、动画和效果；极简或精致设计需要克制、精准和对间距、字体、微妙细节的严密控制。

## 前端原型 HTML 要求

- 保留 PDF 材料中的所有重要需求：产品目标、角色、用户场景、模块、功能点、业务规则、规格、数字、数据表、图表、图示、提示信息、约束和相关表单标签。
- 尽可能把源需求转化为语义化前端 HTML：`header`、`main`、`section`、`article`、`figure`、`figcaption`、`table`、`nav`、`form` 和有意义的标题层级。
- 将 PDF 内容重新组织成 Web 原生原型流程，不要照搬 PDF 页序。
- 包含需求所暗示的页面、模块、组件、表单字段、数据状态、用户操作和导航。
- 使用 CSS 创建原型层级、响应式行为、视觉节奏和有记忆点的品牌表达，避免到处硬编码脆弱的绝对定位。
- 只有当图片代表原始艺术图、复杂图表、签名、扫描件、产品截图、图示、Logo 或难以可靠用 HTML/CSS 复现的设计元素时，才使用提取或渲染图片。
- 如果 PDF 是多页文档，应跨页综合并构建连贯前端原型：应用外壳、导航、仪表盘、功能区块、工作流、表单、表格、详情页、设置页、FAQ 和行动入口等。
- 如果 PDF 包含表格，应根据原型目标输出真实 HTML 表格，或转化为卡片、对比区、仪表盘、规格面板等数据视图。
- 如果 PDF 包含表单，先使用 `forms.md` 和脚本检查字段，再决定是否创建交互式 HTML 表单或产品录入流程。
- 除非用户明确要求，不要生成新的 PDF；默认输出是 HTML/CSS/JS。
- 除非用户明确要求忠实 PDF-to-HTML 转换，不要机械转换或重建 PDF 页面。

## 捆绑资源

### scripts/

可直接运行的 PDF 处理脚本：

- `convert_pdf_to_images.py`：把 PDF 页面渲染为 PNG 图片，用于视觉分析和验证。
- `check_fillable_fields.py`：判断 PDF 是否包含可填写表单字段。
- `extract_form_field_info.py`：从可填写 PDF 中提取字段 ID、类型、位置和选项。
- `extract_form_structure.py`：分析不可填写表单结构、标签、线条、复选框和行边界。
- `create_validation_image.py`：在渲染后的页面图片上绘制字段边界框。
- `check_bounding_boxes.py`：校验生成的表单边界框。
- `fill_fillable_fields.py` 和 `fill_pdf_form_with_annotations.py`：保留自原 PDF skill，用于表单相关工作流。

### forms.md

当 PDF 包含可填写字段、不可填写表单布局、复选框、单选按钮、文本录入区域，或生成的前端原型需要包含交互表单/录入流程时，读取 `forms.md`。

### reference.md

读取 `reference.md` 以了解高级 `pypdfium2` 用法、`pdf-lib` 等 JavaScript 库、更多 PDF 处理示例和故障排查指南。

## 快速参考

| 任务 | 最佳工具 | 用法 |
|------|----------|------|
| 检查需求 PDF | pypdf | `PdfReader("requirements.pdf")` |
| 提取需求文本 | pdfplumber | `page.extract_text()` |
| 提取需求表格 | pdfplumber | `page.extract_tables()` |
| 渲染视觉参考 | bundled script | `python scripts/convert_pdf_to_images.py requirements.pdf output_dir` |
| OCR 扫描版需求 | pytesseract + pdf2image | 先把页面转换为图片 |
| 检测表单需求 | bundled script | `python scripts/check_fillable_fields.py requirements.pdf` |
| 综合生成原型 HTML | HTML/CSS/JS | 语义化、响应式、有设计质量的输出 |
| 设计系统 | CSS variables | 字体、颜色、动效、间距、细节 |
