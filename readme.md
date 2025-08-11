

# **您的个人AI助理：在Windows上部署集成DeepSeek与Gemini的Open Interpreter完整指南**

---

## **引言：欢迎来到桌面自动化新时代**

您是否曾梦想过能用自然语言与您的电脑对话，让它为您处理繁琐的日常任务？例如，自动整理文件、搜索网络信息、甚至操作桌面应用程序。过去，这似乎是科幻电影中的情节，但现在，借助人工智能（AI）的飞速发展，这一切已成为现实。本指南将作为您的专属技术顾问，手把手地指导您——即便您是没有任何编程基础的“小白”用户——如何在您的Windows电脑（简体中文环境）上，一步步搭建一个强大的个人AI助理。

我们将要构建的这个系统，其核心是**Open Interpreter**，一个能理解您的话语并将其转化为实际电脑操作的开源AI代理 1。为了赋予它强大的“大脑”，我们将连接两个业界领先的大语言模型（LLM）：以深度推理和代码能力著称的

**DeepSeek** 3，以及功能全面、表现卓越的

**Google Gemini**。而将这一切无缝粘合起来的“万能转换器”，则是名为**LiteLLM**的中间件，它能让Open Interpreter轻松地与超过100种不同的AI模型对话 5。

本报告将以最详尽、最通俗易懂的方式，为您铺平从零开始的每一步道路。我们将一同完成：

1. **基础环境准备**：正确地在您的Windows系统上安装并配置核心软件。  
2. **获取AI接口密钥**：申请DeepSeek和Gemini的API密钥，这是启动AI大脑的“钥匙”。  
3. **安装与配置核心工具**：安装Open Interpreter，并教会它如何使用我们申请到的两把“钥匙”。  
4. **实战演练**：通过具体、有趣的自动化任务，展示您亲手搭建的AI助理的强大能力。

请放下对技术的畏惧，跟随我们的脚步，准备好迎接一场激动人心的桌面自动化革命。完成本指南后，您将拥有的不仅仅是一个工具，更是一个能听懂您指令、不知疲倦的个人AI助理。

---

### **第一部分：奠定基石——为AI准备您的Windows系统**

在召唤强大的AI助理之前，我们必须先为它的降临准备好一个稳定、配置正确的“家”。这个“家”就是您的Windows操作系统。本部分将指导您完成最关键的准备工作，不仅告诉您“做什么”，更会解释“为什么”，确保您在起步阶段就打下坚实的基础，避免未来可能遇到的常见问题。

#### **1.1 新手指南：在Windows 11上正确安装Python**

**背景介绍**：Python是一种强大而流行的编程语言，它是我们即将安装的核心工具Open Interpreter的“母语”。因此，正确安装Python是我们整个旅程的第一步，也是至关重要的一步。对于Windows用户，有两种主流的安装方式，但考虑到我们的最终目标——让AI深度控制电脑，选择正确的安装方式将为我们规避掉许多潜在的麻烦。

安装方法的战略选择  
微软的官方新手指南提供了两种安装路径：通过Microsoft Store（微软应用商店）安装，或从Python官方网站（python.org）手动下载安装包进行安装 7。

* **微软应用商店版**：这个版本对新手非常友好，安装简单，能自动处理复杂的环境配置，并提供自动更新 7。然而，它的便利性是有代价的。应用商店的应用运行在一个相对隔离的“沙箱”环境中，这意味着它对电脑文件系统的访问权限受到了限制。例如，它可能无法自由地读写所有文件夹，而是只能在特定的私有目录中操作 8。  
* **官网安装包版**：从python.org下载的安装程序提供的是一个完整、无限制的Python环境 9。它需要我们在安装过程中手动勾选一个关键选项，但一旦安装完成，它将拥有与系统完全交互的能力。

考虑到Open Interpreter的设计初衷就是为了打破“沙箱”的限制，让AI能够全面地操作本地文件、运行各种程序 1，应用商店版的权限限制显然与我们的目标背道而驰。为了避免未来AI在执行任务时因权限不足而失败，我们必须选择官网安装包版。这虽然需要多一次点击，但却是通往成功的正确道路。

**具体安装步骤**

1. **下载安装程序**：  
   * 打开您的浏览器，访问Python官方网站的下载页面：https://www.python.org/downloads/ 9。  
   * 网站会自动检测您的操作系统并推荐最新版本。点击“Download Python X.X.X”按钮（X代表版本号）下载安装程序。  
2. **运行安装程序**：  
   * 下载完成后，双击运行.exe安装文件。  
   * 您将看到安装界面的第一个页面。**这是整个安装过程中最关键的一步！** 在窗口底部，请务必勾选 **“Add Python to PATH”** 这个选项 8。这个选项的作用我们将在下一节详细解释，现在请务必确保它被选中。  
   * 勾选该选项后，点击“Install Now”开始标准安装。  
3. **完成安装**：  
   * 安装过程可能需要几分钟。完成后，您会看到一个“Setup was successful”的界面。  
   * 在这个界面上，您可能会看到一个“Disable path length limit”的选项。点击它可以解除Windows系统默认的260个字符的路径长度限制，这对于处理深层嵌套的文件很有帮助，建议点击 8。  
   * 最后，点击“Close”关闭安装程序。

至此，Python已经成功地安装在您的电脑上了。我们刚刚勾选的那个神秘的“PATH”选项，将是我们下一步要解密的核心。

#### **1.2 解密PATH：让您的电脑知道Python在哪里**

**背景介绍**：刚刚我们在安装Python时勾选了“Add Python to PATH”。现在，让我们来揭开它神秘的面纱。这是新手在命令行操作中最容易遇到的“拦路虎”，理解它，您就跨过了通往更广阔技术世界的一道重要门槛。

PATH是什么？一个简单的比喻  
您可以将Windows的PATH环境变想象成您手机通讯录里的“常用联系人”列表 10。当您想给朋友打电话时，您不会去翻找那本厚厚的、记录了城市里所有人电话号码的电话簿，而是直接在“常用联系人”里找到他的名字，点击拨号。  
同理，当您在电脑的“命令提示符”（一个用来输入指令的黑色窗口）里输入python这个命令时，电脑需要知道去哪里找那个叫做python.exe的可执行程序。如果Python的安装路径没有被添加到PATH这个“常用联系人”列表里，电脑就会在庞大的硬盘里迷路，然后告诉您：“我不认识‘python’这个命令” 10。

将Python添加到PATH，就等于告诉Windows：“嘿，以后只要有人喊‘python’，你就去这个文件夹（例如 C:\\Python311）里找，它就在那儿。”这样，无论您在哪个文件夹下打开命令提示符，都可以随时随地“呼叫”Python。

如何通过图形界面配置PATH  
如果在安装时不小心忘记勾选“Add Python to PATH”，或者您想确认一下配置是否正确，可以按照以下步骤手动操作。这套方法在Windows 11和Windows 10上基本一致 11。

1. **打开系统属性窗口**：  
   * 点击屏幕左下角的“开始”按钮。  
   * 在搜索框中输入“环境变量”，然后从搜索结果中选择“编辑系统环境变量” 12。  
   * 系统会弹出一个名为“系统属性”的窗口。  
2. **进入环境变量设置**：  
   * 在“系统属性”窗口中，确保您位于“高级”选项卡下。  
   * 点击右下角的“环境变量...”按钮 13。  
3. **编辑Path变量**：  
   * 在弹出的“环境变量”窗口中，您会看到上下两个区域：“用户变量”和“系统变量”。我们通常修改“系统变量”中的Path，这样设置对所有用户都生效。  
   * 在“系统变量”区域中，找到名为“Path”的变量，用鼠标单击选中它，然后点击“编辑...”按钮 15。  
4. **添加Python路径**：  
   * 现在您会看到一个“编辑环境变量”的列表，里面是所有已经“登记在册”的程序路径。  
   * 点击右上角的“新建”按钮。  
   * 您需要添加两个路径：一个是Python主程序的路径，另一个是Python脚本工具（比如pip）的路径。通常它们是：  
     * C:\\Users\\您的用户名\\AppData\\Local\\Programs\\Python\\PythonXX  
     * C:\\Users\\您的用户名\\AppData\\Local\\Programs\\Python\\PythonXX\\Scripts\\  
       （请将“您的用户名”替换成您自己的Windows用户名，并将“XX”替换成您安装的Python版本号，例如311代表3.11版本）。  
   * 每添加一个路径后按Enter键确认。  
   * 添加完毕后，一路点击“确定”关闭所有窗口，让设置生效。

**重要提示**：修改了环境变量后，需要重新打开一个新的命令提示符窗口，新的设置才会生效 16。

#### **1.3 验证您的成果：快速检查Python与Pip**

**背景介绍**：在继续前进之前，我们需要进行一次快速的“体检”，确保我们的基础环境已经准备就绪。这一步不仅能确认之前的操作是否成功，也能给您带来完成第一阶段任务的成就感。

**验证步骤**

1. **打开命令提示符**：  
   * 再次点击“开始”按钮，输入cmd，然后打开“命令提示符”应用程序。  
2. **检查Python版本**：  
   * 在黑色的命令提示符窗口中，输入以下命令，然后按Enter键：  
     Bash  
     python \--version

   * 如果一切正常，电脑会显示出您安装的Python版本号，例如 Python 3.11.5 17。这证明电脑已经能通过PATH找到Python了。  
3. **检查Pip版本**：  
   * pip是Python的包管理器，是我们接下来安装Open Interpreter的“应用商店” 7。它随Python一同安装。输入以下命令来验证它是否也配置正确：  
     Bash  
     pip \--version

   * 或者使用一个更可靠的命令：  
     Bash  
     python \-m pip \--version

   * 同样，如果成功，您会看到pip的版本信息以及它的安装路径 18。

如果您能顺利看到这两个版本号，那么恭喜您！您已经为您的AI助理打下了坚实的地基。现在，让我们去为这个助理寻找它聪明的“大脑”——获取API密钥。

---

### **第二部分：获取“大脑”——申请DeepSeek与Gemini的API密钥**

我们的AI助理（Open Interpreter）本身只是一个能够执行命令的“躯壳”，它需要连接到强大的大语言模型（LLM）才能进行思考。在本部分，我们将为它申请两个不同“大脑”的访问权限。这个访问权限，就是我们常说的API密钥（API Key）。您可以把API密钥想象成一把独一无二的、能打开AI模型智慧大门的钥匙。

#### **2.1 探索DeepSeek平台：从注册到获取您的第一把API密钥**

**背景介绍**：DeepSeek是由中国公司研发的一系列高性能AI模型，尤其在代码生成和逻辑推理方面表现出色，非常适合用于自动化任务。它的API服务价格极具竞争力，让个人开发者也能以极低的成本使用顶尖的AI能力 20。

**获取步骤**

1. **访问并注册平台**：  
   * 打开浏览器，访问DeepSeek的官方API平台：https://platform.deepseek.com/ 22。  
   * 您可以使用电子邮箱或Google账户进行注册 23。按照页面提示完成注册和登录流程。  
2. **创建API密钥**：  
   * 登录成功后，您会进入平台的主控制台（Dashboard）。  
   * 在页面左侧的导航栏中，找到并点击“API Keys”（API密钥）菜单项 24。  
   * 在API密钥管理页面，点击“Create new secret key”（创建新的密钥）按钮。  
3. **复制并妥善保管**：  
   * 系统会立即为您生成一长串以sk-开头的字符，这就是您的API密钥。  
   * **请立即点击复制按钮，并将这串密钥粘贴到一个安全的地方**（例如，一个受密码保护的记事本文件中）。**因为安全原因，这个密钥只会出现一次，关闭弹窗后您将无法再次查看它** 22。如果丢失，只能重新创建一个。

关于DeepSeek的定价  
DeepSeek的API采用按量计费模式，单位是“百万tokens” 25。Token是AI模型处理文本的基本单位，可以简单理解为一个单词或一个汉字。其定价非常低廉，例如，  
deepseek-chat模型的输入价格（缓存未命中）为每百万tokens 0.27美元，输出为1.10美元 25。对于个人日常使用和实验来说，花费通常非常小 21。

#### **2.2 接入Google Gemini：在AI Studio中生成密钥**

**背景介绍**：Gemini是Google开发的旗舰级多模态AI模型系列，能力非常全面。Google为开发者提供了一个名为AI Studio的在线平台，我们可以在这里轻松获取用于个人项目的免费API密钥。

**获取步骤**

1. **访问Google AI Studio**：  
   * 打开浏览器，访问Google AI Studio的官方网站：https://aistudio.google.com/ 27。  
   * 您需要使用您的Google账户登录。  
2. **生成API密钥**：  
   * 登录后，在页面左侧的导航栏中，点击“Get API key”（获取API密钥） 27。  
   * 在打开的页面中，点击“Create API key in new project”（在新项目中创建API密钥）。  
   * 系统会自动为您在一个Google Cloud项目中生成API密钥。  
3. **复制并保存**：  
   * 弹出的窗口中会显示一长串字符，这就是您的Gemini API密钥。同样地，请立即复制并妥善保管它 28。

关于Gemini的免费套餐  
Google为Gemini API提供了慷慨的免费使用额度。在免费套餐下，您可以享受一定的每分钟请求数（RPM）和每日请求数（RPD）限制，这对于学习、测试和个人项目来说绰绰有余 29。例如，Gemini 2.5 Pro的免费套餐限制为每分钟5次请求，每天100次请求 31。当您的项目需要更高的请求频率时，可以随时在Google Cloud控制台为该项目绑定支付方式，升级到按量付费计划 32。

#### **2.3 安全管理您的密钥：配置Windows环境变量**

**背景介绍**：现在我们手握两把威力强大的“钥匙”。直接将它们写在代码里，或者每次运行时都手动输入，都是非常不安全且低效的做法。正确的做法是将它们设置为系统的环境变量。

为什么使用环境变量？  
这个概念对新手可能有些陌生，但它非常重要。您可以这样理解：将API密钥直接写在程序代码里，就像是把您家的钥匙上刻上了您的家庭住址，一旦代码泄露，钥匙和地址就一并暴露了。而使用环境变量，则更像是您告诉您的电脑管家：“当需要DeepSeek的钥匙时，去我书房的第一个抽屉里找；需要Gemini的钥匙时，去第二个抽屉里找。” 抽屉的名字（变量名）是固定的，但里面的钥匙（密钥值）只有您和管家知道，并且可以随时更换，而无需修改管家的工作手册（程序代码）。这种“配置与代码分离”的原则是软件开发中的一个核心最佳实践，它让我们的设置更安全、更灵活 33。  
配置步骤  
这个过程与我们在1.2节中编辑Path变量的步骤非常相似。

1. **再次打开环境变量窗口**：  
   * 按照1.2节的步骤，通过“开始”菜单搜索“环境变量”，进入“系统属性”-\>“高级”-\>“环境变量...”。  
2. **新建用户变量**：  
   * 这次我们将在上半部分的“用户变量”区域进行操作，这样设置只对当前登录的Windows用户生效。  
   * 点击“新建...”按钮 11。  
3. **添加DeepSeek密钥**：  
   * 在“新建用户变量”窗口中，填写以下信息：  
     * **变量名**：DEEPSEEK\_API\_KEY （请确保名称完全一致，这是程序识别的“暗号”）  
     * **变量值**：粘贴您之前从DeepSeek平台复制的sk-开头的密钥。  
   * 点击“确定”。  
4. **添加Gemini密钥**：  
   * 再次点击“新建...”。  
   * 填写以下信息：  
     * **变量名**：GEMINI\_API\_KEY  
     * **变量值**：粘贴您之前从Google AI Studio复制的密钥。  
   * 点击“确定”。  
5. **保存并生效**：  
   * 一路点击“确定”关闭所有设置窗口。  
   * **重要**：和修改Path一样，您需要重新打开一个新的命令提示符窗口，这些新设置的变量才能被读取到。

为了确保万无一失，请参考下方的表格核对您的设置。

**关键数据表：API密钥环境变量参考**

| 服务提供商 | 环境变量名称 (Variable Name) | 示例值 (Variable Value) |
| :---- | :---- | :---- |
| DeepSeek AI | DEEPSEEK\_API\_KEY | sk-xxxxxxxxxxxxxxxxxxxxxxxx |
| Google Gemini | GEMINI\_API\_KEY | AIzaSyxxxxxxxxxxxxxxxxxxxxxxx |

完成这一部分后，您的电脑不仅安装了必要的软件，还安全地保管了通往两个强大AI大脑的钥匙。接下来，我们将正式组装我们的AI助理。

---

### **第三部分：组装引擎——安装并配置Open Interpreter**

万事俱备，只欠东风。现在，我们将进入核心环节：安装Open Interpreter，并配置它，使其能够利用我们刚刚设置好的API密钥，驱动DeepSeek和Gemini模型进行思考和行动。

#### **3.1 安装Open Interpreter：您在命令行中的第一步**

**背景介绍**：有了Python环境和API密钥，我们现在可以通过Python的包管理器pip来安装Open Interpreter主程序。

**安装命令**

1. **打开命令提示符**：确保您打开的是一个新的命令提示符窗口，以便之前设置的环境变量能够生效。  
2. **执行安装命令**：在窗口中输入以下命令，然后按Enter键。  
   Bash  
   pip install open-interpreter

   pip会自动从官方仓库下载并安装Open Interpreter及其所有必要的依赖包 2。

常见问题与解决方案：应对安装错误  
对于Windows用户，在安装过程中可能会遇到一个与llama-cpp-python相关的编译错误 35。这是因为某些依赖包需要从源代码编译，而您的系统可能缺少必要的编译工具。

* **错误信息**：您可能会看到类似 Building wheel for llama-cpp-python... error 或需要Microsoft Visual C++ Build Tools的提示。  
* **解决方案**：  
  1. 访问微软官方的Visual Studio下载页面。  
  2. 找到“Visual Studio Tools”部分，下载“Build Tools for Visual Studio”。  
  3. 在安装时，确保勾选“使用C++的桌面开发”工作负载。  
  4. 安装完成后，重启电脑，然后再次尝试运行pip install open-interpreter命令。

这种主动的故障排除能为您节省大量搜索和调试的时间，让安装过程更加顺畅。

#### **3.2 LiteLLM的魔力：Open Interpreter如何与任何AI对话**

**背景介绍**：您可能会好奇，为什么一个叫Open Interpreter的工具，既能调用DeepSeek，又能调用Gemini，甚至还能调用其他上百种模型？这背后的“魔法师”就是LiteLLM 5。

LiteLLM是一个开源库，它被无缝地集成在Open Interpreter内部。它的核心作用是**统一API接口** 36。

一个形象的比喻：万能旅行转换插头  
您可以将LiteLLM想象成一个功能强大的“万能旅行转换插头”。当您出国旅行时，不同国家的电源插座标准各不相同。您不需要为每个国家都准备一个专门的充电器，只需要一个万能转换插头即可。  
在这个比喻中：

* **您的电器（如手机充电器）**：就是Open Interpreter发出的指令。  
* **不同国家的电源插座**：代表DeepSeek、Gemini、OpenAI等不同AI服务商的API接口，它们各有各的“形状”和“规格”。  
* **LiteLLM**：就是那个万能转换插头。您只需将您的“电器”插在LiteLLM上，它就会自动识别您要去哪个“国家”（即调用哪个AI模型），并智能地将电流（API请求）转换成该国插座能接受的正确形式。

正是因为有了LiteLLM，Open Interpreter才能如此灵活，让我们可以轻松地在各种AI模型之间切换，而无需修改任何核心代码 37。

#### **3.3 最终连接：配置Open Interpreter使用您的模型**

**背景介绍**：这是最激动人心的配置环节。我们将正式告诉Open Interpreter，我们希望它使用哪个“大脑”来思考。我们将介绍两种方法：一种是快速、临时的命令行方式，另一种是更高效、可复用的配置文件方式。

学习路径：从临时到永久  
对于新手而言，最佳的学习路径是先通过简单、即时生效的方法获得成功体验，建立信心，然后再学习更高级、更长效的管理方法。因此，我们将先用命令行参数进行第一次运行，然后教您如何创建配置文件来“保存”您的设置。  
**方法一：快速启动（命令行参数）**

1. **首次运行**：  
   * 打开一个新的命令提示符窗口。  
   * 输入 interpreter 并按Enter。  
   * 程序会进行初始化。由于我们已经将API密钥设置为环境变量，当它询问API Key时，您可以直接按Enter键跳过。程序会自动从环境中读取密钥。  
2. **指定模型运行**：  
   * 现在，您可以在启动时通过--model参数直接指定要使用的AI模型。这里的模型名称需要遵循LiteLLM的规范，即提供商名称/模型具体名称 5。  
   * **要使用Google Gemini**，输入以下命令：  
     Bash  
     interpreter \--model gemini/gemini-pro

   * **要使用DeepSeek的通用聊天模型**，输入以下命令：  
     Bash  
     interpreter \--model deepseek/deepseek-chat

   * 执行命令后，您会进入一个交互式聊天界面，此时Open Interpreter的“大脑”就是您指定的模型。

这种方法的优点是简单直接，立竿见影。但缺点是每次启动都需要重新输入长长的模型名称，比较繁琐。

**方法二：智能配置（使用Profiles配置文件）**

为了更方便地在不同模型间切换，Open Interpreter引入了“Profiles”（配置文件）的概念。每个Profile就是一个.yaml格式的文本文件，里面保存了一套完整的配置 38。

1. **找到Profiles文件夹**：  
   * 在命令提示符中，输入以下命令：  
     Bash  
     interpreter \--profiles

   * 系统会自动打开一个文件夹。这里就是存放所有配置文件的位置。  
2. **创建DeepSeek配置文件**：  
   * 在该文件夹中，新建一个文本文档，将其重命名为 deepseek.yaml （注意后缀是.yaml）。  
   * 用记事本或任何文本编辑器打开它，然后将以下内容完整地复制粘贴进去：  
     YAML  
     llm:  
       model: deepseek/deepseek-reasoner

   * 保存并关闭文件。这里我们选择了deepseek-reasoner模型，它在处理复杂任务时更强大 40。  
3. **创建Gemini配置文件**：  
   * 同样地，在该文件夹中再新建一个文本文档，重命名为 gemini.yaml。  
   * 打开它，并将以下内容复制粘贴进去：  
     YAML  
     llm:  
       model: gemini/gemini-pro

   * 保存并关闭文件。  
4. **使用配置文件启动**：  
   * 现在，启动Open Interpreter变得异常简单。  
   * **要使用DeepSeek**，只需在命令提示符中输入：  
     Bash  
     interpreter \--profile deepseek

   * **要使用Gemini**，则输入：  
     Bash  
     interpreter \--profile gemini

通过这种方式，您将复杂的配置保存为了简单的“快捷方式”，极大地提高了效率。

关键数据表：模型配置参考  
为了避免在输入模型名称时出现任何拼写错误，下表为您提供了可以直接复制使用的命令和配置内容。这是成功配置的关键，任何一个字符的错误都可能导致连接失败。

| AI模型 | LiteLLM模型字符串 | 示例命令 | Profile (.yaml) 内容 |
| :---- | :---- | :---- | :---- |
| DeepSeek (通用聊天) | deepseek/deepseek-chat | interpreter \--model deepseek/deepseek-chat | llm:   model: deepseek/deepseek-chat |
| DeepSeek (推理增强) | deepseek/deepseek-reasoner | interpreter \--model deepseek/deepseek-reasoner | llm:   model: deepseek/deepseek-reasoner |
| Google Gemini Pro | gemini/gemini-pro | interpreter \--model gemini/gemini-pro | llm:   model: gemini/gemini-pro |
| Google Gemini Flash | gemini/gemini-1.5-flash-latest | interpreter \--model gemini/gemini-1.5-flash-latest | llm:   model: gemini/gemini-1.5-flash-latest |

至此，您的个人AI助理已完全组装并调试完毕。它拥有了两个强大的“大脑”，并且您已经学会了如何为它切换大脑。现在，让我们进入最激动人心的部分——指挥它完成实际任务。

---

### **第四部分：发号施令——自动化任务实战指南**

系统已经搭建完成，现在是检验成果的时刻。本部分将通过一系列由浅入深的实际案例，向您展示如何通过自然语言指令，让您的AI助理完成各种自动化任务。您将亲眼见证，简单的文字如何转化为电脑屏幕上的真实操作。

#### **4.1 您的第一次对话：基础文件管理**

**目标**：让我们从最基础、最安全，也最直观的任务开始：在您的桌面上创建文件和文件夹。这能让您快速建立与AI协作的信心。

**操作步骤**

1. **启动Open Interpreter**：  
   * 打开命令提示符，选择一个您想使用的模型启动。让我们先用Gemini试试：  
     Bash  
     interpreter \--profile gemini

2. **下达指令**：  
   * 在\>提示符后，输入以下中文指令。您可以直接复制粘贴：  
     在我的桌面上创建一个名为“AI测试”的文件夹，然后在该文件夹内创建一个名为“hello.txt”的文本文件，内容是“你好，世界！”

   * 按Enter键发送指令。  
3. **授权执行**：  
   * Open Interpreter会将您的指令发送给Gemini。Gemini会“思考”并生成一段用于完成这个任务的Python代码。  
   * 代码生成后，Open Interpreter会将其显示在屏幕上，并询问您是否允许执行：Would you like to run this code? (y/n)。  
   * 仔细看一下代码，您会发现它做的正是您要求的事情。输入y并按Enter键表示同意。  
4. **见证奇迹**：  
   * 代码执行后，您可以切换到您的Windows桌面，会发现一个名为“AI测试”的新文件夹已经出现。打开它，里面静静地躺着一个hello.txt文件，文件内容正是“你好，世界！” 41。

这就是Open Interpreter的核心工作流程：**理解 \-\> 思考（生成代码） \-\> 请求确认 \-\> 执行**。

#### **4.2 自动化的网络“冲浪者”：进行网页研究**

**目标**：接下来，让我们展示AI助理更强大的能力——连接互联网，并为您搜集、整理信息。

**操作步骤**

1. **下达研究指令**：  
   * 在Open Interpreter的交互界面中，输入以下指令：  
     帮我用浏览器搜索今天关于人工智能的最新三条新闻，并为我总结每条新闻的核心内容，最后将结果保存到桌面“AI测试”文件夹下的一个名为“新闻摘要.txt”的文件里。

2. **观察AI的行动**：  
   * 这一次，AI生成的代码会更加复杂。它可能会使用Python库来打开Chrome浏览器、执行Google搜索、访问搜索结果的链接、抓取网页内容，然后调用自身的语言能力进行总结 1。  
   * 您会看到代码块和执行确认的提示交替出现。AI可能会分步执行，例如先执行搜索，再逐一访问链接。您只需在每次提示时输入y即可。  
3. **获取结果**：  
   * 任务完成后，AI会告知您。此时，您可以打开桌面上的“AI测试”文件夹，会发现多了一个“新闻摘要.txt”文件。打开它，里面就是AI为您整理好的新闻摘要。

这个案例展示了AI助理如何将与外部世界（互联网）的交互能力和自身的语言理解能力结合起来，完成复杂的信息处理任务。

#### **4.3 高级控制：自动化操作Windows图形界面（GUI）**

**目标**：这是最具挑战性也最令人兴奋的功能——直接操作桌面软件，就像一个无形的“机器人”在帮您点击鼠标、敲击键盘。我们将以操作Windows自带的“记事本”为例。

背景知识：中文环境下的特殊挑战  
当AI需要自动化操作图形界面（GUI）时，它通常会依赖一个名为pywinauto的Python库 42。这个库通过识别窗口的标题、按钮的文字等信息来定位并操作它们 44。在简体中文版的Windows中，这些标题和文字都是中文的，例如“无标题 \- 记事本”、“文件”、“保存”等。  
这就带来了一个关键要求：**指令必须极其精确**。pywinauto需要程序告诉它要操作的控件的**确切**中文字符 46。因此，您下达的指令也必须包含这些确切的文字，才能让AI生成正确的代码。模糊的指令，如“点击保存按钮”，可能会因为AI不知道这个按钮在中文里具体叫“保存”还是“储存”而失败。

**操作步骤**

1. **下达精确的GUI操作指令**：  
   * 在Open Interpreter中，输入以下非常详细的指令：  
     打开记事本程序。在记事本里输入“这是一个自动化测试”。然后点击菜单栏的“文件(F)”，在弹出的菜单里点击“另存为(A)...”。在“另存为”窗口中，为文件命名为“测试文件.txt”，最后点击“保存(S)”按钮。

   * **注意**：这里的“文件(F)”、“另存为(A)...”、“保存(S)”都尽可能地模仿了您在记事本菜单和对话框中看到的真实文本。这种精确性是成功的关键。  
2. **授权并观察**：  
   * AI会生成一系列pywinauto代码。您会看到代码中出现了您指令里的中文字符串，例如app\['无标题 \- 记事本'\]或app.另存为.保存.click()。  
   * 依次授权执行。您会看到记事本窗口被自动打开，文字被输入，菜单被点击，对话框被填写并确认——整个过程无需您触碰鼠标和键盘。  
3. **验证结果**：  
   * 任务完成后，您可以在默认的文档文件夹中找到一个名为“测试文件.txt”的新文件，内容正是“这是一个自动化测试”。

这个案例充分展示了AI助理作为“数字劳动力”的潜力，能够模拟人类用户完成在图形界面上的重复性操作。

#### **4.4 战略性AI：如何以及为何在DeepSeek与Gemini之间切换**

**目标**：您已经成功搭建了一个拥有两个“大脑”的AI助理，并学会了如何指挥它。最后一步，是学会如何成为一个聪明的“指挥官”，根据不同的任务，为它选择最合适的“大脑”。

**不同模型的优势与适用场景**

* **Google Gemini (通过 interpreter \--profile gemini 启动)**：  
  * **优势**：通用能力强，拥有免费的使用额度，非常适合处理日常的、非重度的任务。  
  * **适用场景**：  
    * **日常问答**：当您有任何常识性问题时。  
    * **文本创作**：撰写邮件、报告草稿、社交媒体帖子等。  
    * **轻量级研究**：进行简单的网络信息搜集和总结。  
    * **免费额度内的所有任务**：当您想控制成本时，优先使用Gemini的免费额度。  
* **DeepSeek (通过 interpreter \--profile deepseek 启动)**：  
  * **优势**：在代码生成、逻辑推理和处理复杂指令方面有特长 47。其API价格极低，适合进行大规模或高强度的计算任务。  
  * **适用场景**：  
    * **编程与代码分析**：当您需要AI编写脚本、调试代码或解释代码逻辑时。  
    * **复杂任务规划**：对于需要多个步骤、严密逻辑的自动化流程（例如前面复杂的GUI操作），deepseek-reasoner模型可能是更好的选择。  
    * **长文档处理**：当需要分析和总结非常长的文本时。  
    * **Gemini免费额度用尽后**：当您当天的Gemini免费请求次数用完，但仍需继续工作时，切换到成本极低的DeepSeek是明智之选。

成为策略家  
通过使用--profile命令，您可以像切换工具一样轻松地切换AI的“大脑”。这种灵活性是您这套系统的核心优势。面对不同的挑战，思考一下哪个模型更适合，然后用简单的命令切换过去。这能让您在实现自动化的同时，最大化效率并最小化成本。

---

### **结论：您已开启未来**

恭喜您！通过遵循本指南，您已经从一个自认的“小白用户”成长为一名能够部署和指挥高级AI助理的实践者。您不仅成功地在Windows系统上搭建了一个集成Open Interpreter、LiteLLM、DeepSeek和Gemini的复杂系统，更重要的是，您掌握了这背后的核心理念和操作方法。

您所构建的，远不止是一个新奇的玩具。这是一个强大的生产力引擎，一个能够将您的想法转化为实际行动的个人助理。从今天起，那些重复、繁琐的电脑操作都可以交给它来完成，让您能将宝贵的时间和精力投入到更具创造性的工作中。

这趟旅程为您打开了一扇通往未来的窗户。AI代理技术正在飞速发展，而您已经站在了这股浪潮的前沿。继续探索、不断尝试，用您的想象力去发掘这个AI助理的无限潜能。无论是自动化您的工作流程，还是学习新的编程知识，亦或是实现一个有趣的创意项目，您的AI助理都将是您最忠实、最得力的伙伴。

欢迎来到人机协作的新纪元。您的桌面自动化之旅，现在才刚刚开始。

#### **引用的著作**

1. openinterpreter/open-interpreter: A natural language interface for computers \- GitHub, 访问时间为 八月 11, 2025， [https://github.com/openinterpreter/open-interpreter](https://github.com/openinterpreter/open-interpreter)  
2. Open Interpreter: Introduction, 访问时间为 八月 11, 2025， [https://docs.openinterpreter.com/](https://docs.openinterpreter.com/)  
3. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning \- arXiv, 访问时间为 八月 11, 2025， [https://arxiv.org/pdf/2501.12948](https://arxiv.org/pdf/2501.12948)  
4. DeepSeek Coder, 访问时间为 八月 11, 2025， [https://deepseekcoder.github.io/](https://deepseekcoder.github.io/)  
5. Open Interpreter-How It Works Supported LLMs Getting Started \- Acorn Labs, 访问时间为 八月 10, 2025， [https://www.acorn.io/resources/learning-center/open-interpreter/](https://www.acorn.io/resources/learning-center/open-interpreter/)  
6. Providers | liteLLM, 访问时间为 八月 11, 2025， [https://docs.litellm.ai/docs/providers](https://docs.litellm.ai/docs/providers)  
7. Get started using Python on Windows for beginners \- Microsoft Learn, 访问时间为 八月 11, 2025， [https://learn.microsoft.com/en-us/windows/python/beginners](https://learn.microsoft.com/en-us/windows/python/beginners)  
8. 4\. Using Python on Windows — Python 3.13.6 documentation, 访问时间为 八月 11, 2025， [https://docs.python.org/3/using/windows.html](https://docs.python.org/3/using/windows.html)  
9. Download Python | Python.org, 访问时间为 八月 11, 2025， [https://www.python.org/downloads/](https://www.python.org/downloads/)  
10. How to Add Python to PATH – Real Python, 访问时间为 八月 11, 2025， [https://realpython.com/add-python-to-path/](https://realpython.com/add-python-to-path/)  
11. How to View and Manage Environment Variables In Windows | NinjaOne, 访问时间为 八月 11, 2025， [https://www.ninjaone.com/blog/how-to-view-and-manage-environment-variables/](https://www.ninjaone.com/blog/how-to-view-and-manage-environment-variables/)  
12. How To Add/Edit Path Environment Variable In Windows 11 \- C\# Corner, 访问时间为 八月 11, 2025， [https://www.c-sharpcorner.com/article/how-to-addedit-path-environment-variable-in-windows-11/](https://www.c-sharpcorner.com/article/how-to-addedit-path-environment-variable-in-windows-11/)  
13. fullscale.io, 访问时间为 八月 11, 2025， [https://fullscale.io/blog/how-to-set-the-windows-path/](https://fullscale.io/blog/how-to-set-the-windows-path/)  
14. How to Set the Path and Environment Variables in Windows \- Computer Hope, 访问时间为 八月 11, 2025， [https://www.computerhope.com/issues/ch000549.htm](https://www.computerhope.com/issues/ch000549.htm)  
15. How to Edit Environment Variables on Windows 10 or 11 \- How-To Geek, 访问时间为 八月 11, 2025， [https://www.howtogeek.com/787217/how-to-edit-environment-variables-on-windows-10-or-11/](https://www.howtogeek.com/787217/how-to-edit-environment-variables-on-windows-10-or-11/)  
16. Windows 11 and environment variables configuration | by Fernando Silva \- Medium, 访问时间为 八月 11, 2025， [https://medium.com/@eng.fernandosilva/windows-11-and-environment-variables-configuration-2aea1e800fda](https://medium.com/@eng.fernandosilva/windows-11-and-environment-variables-configuration-2aea1e800fda)  
17. Setup \- Open Interpreter, 访问时间为 八月 11, 2025， [https://docs.openinterpreter.com/getting-started/setup](https://docs.openinterpreter.com/getting-started/setup)  
18. Checking whether pip is installed? \- python \- Stack Overflow, 访问时间为 八月 11, 2025， [https://stackoverflow.com/questions/40868345/checking-whether-pip-is-installed](https://stackoverflow.com/questions/40868345/checking-whether-pip-is-installed)  
19. How to Install pip on Windows \- phoenixNAP, 访问时间为 八月 11, 2025， [https://phoenixnap.com/kb/install-pip-windows](https://phoenixnap.com/kb/install-pip-windows)  
20. DeepSeek Pricing: How Much Does It Cost & Is It Worth It In 2025? | Team-GPT, 访问时间为 八月 11, 2025， [https://team-gpt.com/blog/deepseek-pricing/](https://team-gpt.com/blog/deepseek-pricing/)  
21. Deepseek Pricing : r/SillyTavernAI \- Reddit, 访问时间为 八月 11, 2025， [https://www.reddit.com/r/SillyTavernAI/comments/1l1o4n1/deepseek\_pricing/](https://www.reddit.com/r/SillyTavernAI/comments/1l1o4n1/deepseek_pricing/)  
22. DeepSeek Platform, 访问时间为 八月 11, 2025， [https://platform.deepseek.com/](https://platform.deepseek.com/)  
23. DeepSeek, 访问时间为 八月 11, 2025， [https://chat.deepseek.com/](https://chat.deepseek.com/)  
24. How to Get DeepSeek Free API and Supercharge Your API ... \- Apidog, 访问时间为 八月 11, 2025， [https://apidog.com/blog/how-to-get-deepseek-free-api/](https://apidog.com/blog/how-to-get-deepseek-free-api/)  
25. Models & Pricing \- DeepSeek API Docs, 访问时间为 八月 11, 2025， [https://api-docs.deepseek.com/quick\_start/pricing](https://api-docs.deepseek.com/quick_start/pricing)  
26. DeepSeek API: A Guide With Examples and Cost Calculations \- DataCamp, 访问时间为 八月 11, 2025， [https://www.datacamp.com/tutorial/deepseek-api](https://www.datacamp.com/tutorial/deepseek-api)  
27. Get Your Gemini API Key in Google AI Studio (EASY Tutorial) \- YouTube, 访问时间为 八月 11, 2025， [https://www.youtube.com/watch?v=RVGbLSVFtIk](https://www.youtube.com/watch?v=RVGbLSVFtIk)  
28. Gemini API quickstart | Google AI for Developers, 访问时间为 八月 11, 2025， [https://ai.google.dev/gemini-api/docs/quickstart](https://ai.google.dev/gemini-api/docs/quickstart)  
29. Gemini Developer API Pricing | Gemini API | Google AI for Developers, 访问时间为 八月 11, 2025， [https://ai.google.dev/gemini-api/docs/pricing](https://ai.google.dev/gemini-api/docs/pricing)  
30. Gemini 2.5 Pro Free API Limits: Complete Guide for Developers (2025) \- Cursor IDE 博客, 访问时间为 八月 11, 2025， [https://www.cursor-ide.com/blog/gemini-2-5-pro-free-api-limits-guide](https://www.cursor-ide.com/blog/gemini-2-5-pro-free-api-limits-guide)  
31. Rate limits | Gemini API | Google AI for Developers, 访问时间为 八月 11, 2025， [https://ai.google.dev/gemini-api/docs/rate-limits](https://ai.google.dev/gemini-api/docs/rate-limits)  
32. Billing | Gemini API | Google AI for Developers, 访问时间为 八月 11, 2025， [https://ai.google.dev/gemini-api/docs/billing](https://ai.google.dev/gemini-api/docs/billing)  
33. Using Gemini API keys | Google AI for Developers, 访问时间为 八月 11, 2025， [https://ai.google.dev/gemini-api/docs/api-key](https://ai.google.dev/gemini-api/docs/api-key)  
34. open-interpreter/docs/language-models/hosted-models/gpt-4-setup.mdx at main \- GitHub, 访问时间为 八月 11, 2025， [https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/language-models/hosted-models/gpt-4-setup.mdx](https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/language-models/hosted-models/gpt-4-setup.mdx)  
35. Commonly faced issues and their solutions · Issue \#164 · openinterpreter/open-interpreter, 访问时间为 八月 11, 2025， [https://github.com/KillianLucas/open-interpreter/issues/164](https://github.com/KillianLucas/open-interpreter/issues/164)  
36. LiteLLM \- Getting Started | liteLLM, 访问时间为 八月 11, 2025， [https://docs.litellm.ai/](https://docs.litellm.ai/)  
37. BerriAI/litellm: Python SDK, Proxy Server (LLM Gateway) to call 100+ LLM APIs in OpenAI format \- \[Bedrock, Azure, OpenAI, VertexAI, Cohere, Anthropic, Sagemaker, HuggingFace, Replicate, Groq\] \- GitHub, 访问时间为 八月 11, 2025， [https://github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)  
38. Profiles \- Open Interpreter, 访问时间为 八月 11, 2025， [https://docs.openinterpreter.com/guides/profiles](https://docs.openinterpreter.com/guides/profiles)  
39. open-interpreter/docs/settings/profiles.mdx at main \- GitHub, 访问时间为 八月 11, 2025， [https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/settings/profiles.mdx](https://github.com/OpenInterpreter/open-interpreter/blob/main/docs/settings/profiles.mdx)  
40. Deepseek \- LiteLLM Docs, 访问时间为 八月 11, 2025， [https://docs.litellm.ai/docs/providers/deepseek](https://docs.litellm.ai/docs/providers/deepseek)  
41. Open Interpreter Use Cases \- Mervin Praison, 访问时间为 八月 10, 2025， [https://mer.vin/2024/01/open-interpreter-use-cases/](https://mer.vin/2024/01/open-interpreter-use-cases/)  
42. pywinauto/pywinauto: Windows GUI Automation with Python (based on text properties) \- GitHub, 访问时间为 八月 10, 2025， [https://github.com/pywinauto/pywinauto](https://github.com/pywinauto/pywinauto)  
43. Automating Windows Applications using Python for Efficiency \- Analytics Vidhya, 访问时间为 八月 10, 2025， [https://www.analyticsvidhya.com/blog/2021/09/automate-windows-applications-using-python/](https://www.analyticsvidhya.com/blog/2021/09/automate-windows-applications-using-python/)  
44. Automating Windows GUIs with Pywinauto: A Practical Guide | by Naveen Kumar Ravi, 访问时间为 八月 10, 2025， [https://naveenrk22.medium.com/automating-windows-guis-with-pywinauto-a-practical-guide-eebd86fdabe6](https://naveenrk22.medium.com/automating-windows-guis-with-pywinauto-a-practical-guide-eebd86fdabe6)  
45. Pywinauto Tutorial to Automate GUI Testing of Windows Apps \- Apriorit, 访问时间为 八月 10, 2025， [https://www.apriorit.com/qa-blog/615-qa-gui-testing-windows-python-pywinauto](https://www.apriorit.com/qa-blog/615-qa-gui-testing-windows-python-pywinauto)  
46. How To's — pywinauto 0.6.8 documentation \- What is pywinauto, 访问时间为 八月 11, 2025， [https://pywinauto.readthedocs.io/en/latest/HowTo.html](https://pywinauto.readthedocs.io/en/latest/HowTo.html)  
47. Reasoning Model (deepseek-reasoner), 访问时间为 八月 11, 2025， [https://api-docs.deepseek.com/guides/reasoning\_model](https://api-docs.deepseek.com/guides/reasoning_model)  
48. DeepSeek-Coder: When the Large Language Model Meets Programming \- The Rise of Code Intelligence \- arXiv, 访问时间为 八月 11, 2025， [https://arxiv.org/html/2401.14196v1](https://arxiv.org/html/2401.14196v1)  
49. Deepseek-R1 \+ RooCode: BEST AI Coding Agent\! Develop a Full-stack App Without Writing ANY Code\! \- YouTube, 访问时间为 八月 11, 2025， [https://www.youtube.com/watch?v=2Frayo\_8ovQ\&pp=0gcJCfwAo7VqN5tD](https://www.youtube.com/watch?v=2Frayo_8ovQ&pp=0gcJCfwAo7VqN5tD)