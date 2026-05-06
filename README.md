[index.html](https://github.com/user-attachments/files/27430393/index.txt)
# lyy-study<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>lyy-学习机系统</title>
<script src="https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial}
body{display:flex;min-height:100vh;background:#f8fafc;color:#1e293b}
.sidebar{width:260px;background:#0f172a;color:#fff;padding:18px;overflow-y:auto;flex-shrink:0}
.sidebar h2{font-size:18px;margin-bottom:16px;color:#38bdf8}
.nav-item{padding:10px 12px;border-radius:6px;margin-bottom:6px;cursor:pointer;transition:all 0.2s}
.nav-item:hover{background:#1e293b}
.nav-item.active{background:#0284c7;color:#fff}
.content{flex:1;padding:24px;overflow-y:auto;min-width:0}
.section{background:#fff;border-radius:12px;padding:22px;margin-bottom:18px;box-shadow:0 2px 10px rgba(0,0,0,0.06)}
.section h1{font-size:22px;color:#0284c7;margin-bottom:12px}
.section h3{font-size:16px;color:#0f172a;margin:12px 0 8px}
.point{color:#0369a1;font-weight:bold}
.key{background:#f0f9ff;padding:10px 12px;border-left:3px solid #0284c7;margin:10px 0;border-radius:6px}
.exercise{background:#f8fafc;padding:12px;border-radius:8px;margin-top:10px}
.graph-toolbar{display:flex;gap:10px;margin-bottom:12px;flex-wrap:wrap}
.graph-toolbar button{padding:6px 14px;border:1px solid #0284c7;background:#fff;color:#0284c7;border-radius:6px;cursor:pointer;font-size:13px;transition:all 0.2s}
.graph-toolbar button:hover,.graph-toolbar button.active{background:#0284c7;color:#fff}
.graph-search{display:flex;gap:8px;margin-bottom:12px}
.graph-search input{flex:1;padding:8px 12px;border:1px solid #e2e8f0;border-radius:6px;font-size:14px}
.graph-search button{padding:8px 16px;background:#0284c7;color:#fff;border:none;border-radius:6px;cursor:pointer;font-size:13px}
#graph-container{width:100%;height:520px;border:1px solid #e2e8f0;border-radius:8px;background:#fff}
.node-detail{background:#f0f9ff;padding:15px;border-radius:8px;margin-top:15px;border-left:4px solid #0284c7;animation:fadeIn 0.3s ease}
.node-detail h4{color:#0284c7;margin-bottom:8px;font-size:16px}
.node-detail p{color:#334155;line-height:1.6;font-size:14px}
.node-detail .tag{display:inline-block;padding:3px 10px;background:#e0f2fe;color:#0284c7;border-radius:12px;font-size:12px;margin:4px 4px 0 0}
.breadcrumb{display:flex;align-items:center;gap:6px;margin-bottom:10px;font-size:13px;color:#64748b;flex-wrap:wrap}
.breadcrumb span{cursor:pointer;color:#0284c7}
.breadcrumb span:hover{text-decoration:underline}
.ai-chat{position:fixed;right:20px;bottom:20px;width:330px;z-index:100}
.ai-box{background:#fff;border-radius:12px;box-shadow:0 4px 20px rgba(0,0,0,0.1);padding:16px}
.ai-box h4{margin-bottom:10px;color:#0284c7}
#ai-input{width:100%;padding:10px;border:1px solid #e2e8f0;border-radius:8px;margin-bottom:10px}
#ai-send{width:100%;padding:9px;background:#0284c7;color:#fff;border:none;border-radius:8px;cursor:pointer}
.answer{margin-top:12px;padding:10px;background:#f1f5f9;border-radius:8px;min-height:40px;font-size:14px}
@keyframes fadeIn{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
@media(max-width:768px){
body{flex-direction:column}
.sidebar{width:100%;max-height:240px}
.content{padding:12px}
#graph-container{height:400px}
.ai-chat{position:relative;right:auto;bottom:auto;width:100%;margin-top:20px}
}
</style>
<base target="_blank">
</head>
<body>

<div class="sidebar">
  <h2>📘 lyy-学习机系统</h2>
  <div class="nav-item active" onclick="go(0)">核心内容</div>
  <div class="nav-item" onclick="go(1)">知识图谱</div>
  <div class="nav-item" onclick="go(2)">核心功能模块</div>
  <div class="nav-item" onclick="go(3)">AI精准学升级</div>
  <div class="nav-item" onclick="go(4)">阶段测评体系</div>
  <div class="nav-item" onclick="go(5)">方程式专项</div>
  <div class="nav-item" onclick="go(6)">实验模块</div>
  <div class="nav-item" onclick="go(7)">新增趣味功能</div>
  <div class="nav-item" onclick="go(8)">分层学习体系</div>
  <div class="nav-item" onclick="go(9)">AI小助手</div>
</div>

<div class="content" id="main"></div>

<div class="ai-chat">
  <div class="ai-box">
    <h4>🤖 AI化学答疑</h4>
    <input id="ai-input" placeholder="请输入你的问题...">
    <button id="ai-send" onclick="askAI()">发送问题</button>
    <div class="answer" id="answer"></div>
  </div>
</div>

<script>
const knowledgeGraph = {
  name: "高中化学",
  value: "高中化学核心知识体系，覆盖必修与选择性必修全部内容",
  children: [
    {
      name: "物质结构与性质",
      value: "从微观角度认识物质的构成与性质规律",
      children: [
        { name: "原子结构", value: "原子核组成、核外电子排布、元素周期律" },
        { name: "化学键", value: "离子键、共价键、金属键的形成与特征" },
        { name: "晶体结构", value: "四大晶体类型的结构与性质对比" }
      ]
    },
    { name: "无机化学体系", value: "系统掌握金属与非金属元素化合物的性质与转化" },
    { name: "化学反应原理", value: "从能量、速率、平衡、电化学角度理解化学反应" },
    { name: "有机化学基础", value: "烃及衍生物的结构、性质与有机合成方法" }
  ]
};

const data = [
{
  title:"lyy-学习机系统 - 核心内容",
  content:`<h3>核心内容（全模块总览）</h3>
<div class="key">本平台覆盖高中化学全体系，包含左侧全部8大核心模块，一站式学习、练习、答疑、测评。</div>
<p>1. <strong>知识图谱</strong>：四大领域可视化，点击查看知识点关联与考点</p>
<p>2. <strong>核心功能模块</strong>：教材同步、方程式、实验、测评全覆盖</p>
<p>3. <strong>AI精准学升级</strong>：智能诊断薄弱点，推荐个性化学习路径</p>
<p>4. <strong>阶段测评体系</strong>：AI组卷、自动批改、错题本、变式训练</p>
<p>5. <strong>方程式专项</strong>：书写、配平、记忆、应用、中考高考真题</p>
<p>6. <strong>实验模块</strong>：虚拟实验室、操作视频、报告自动生成</p>
<p>7. <strong>新增趣味功能</strong>：化学侦探、趣玩、元素互动、化学家故事</p>
<p>8. <strong>分层学习体系</strong>：基础/拔高/进阶三模式，因材施教</p>
<p>9. <strong>AI小助手</strong>：24小时答疑、学习计划、作业批改</p>`,
  重点:"全模块一体化学习，AI赋能，图谱可视化，高效提升化学成绩。",
  exercise:"lyy-学习机系统包含哪8大核心模块？请简述各模块作用。"
},
{
  title:"高中化学知识图谱",
  content:"",
  重点:"点击节点可下钻查看子知识点，叶子节点显示详细考点，支持搜索定位与关联跳转。",
  exercise:"在图谱中找到「电化学」→「原电池」→「电极反应式」，并简述其书写要点。"
},
{
  title:"核心功能模块",
  content:`<h3>基础核心模块</h3>
<p>• 教材同步：必修1/2、选择性必修1-3全内容</p>
<p>• 化学方程式专项：书写、配平、记忆、应用</p>
<p>• 实验操作：虚拟实验室、视频、报告生成</p>
<p>• 阶段测评：单元/模块/期中/期末/高考模拟</p>`,
  重点:"教材同步为核心，实验+方程式+测评三位一体。",
  exercise:"高中化学学习机核心基础模块有哪些？"
},
{
  title:"AI精准学升级",
  content:`<h3>AI精准学（升级版）</h3>
<p>• 知识图谱：平面/立体/星际视图切换</p>
<p>• 层级清晰：模块→章节→知识点→考点</p>
<p>• 薄弱点自动诊断、学习路径智能推荐</p>
<p>• 点击聚焦、关联高亮、可视化学习</p>`,
  重点:"AI诊断薄弱点，图谱可视化，实现精准提升。",
  exercise:"AI精准学知识图谱的优势是什么？"
},
{
  title:"阶段测评体系",
  content:`<h3>智能测评系统</h3>
<p>• AI组卷：自定义范围、知识点、难度、题型</p>
<p>• 自动批改、错题自动收录、错题变式训练</p>
<p>• 学情分析、能力评估、与图谱联动补弱</p>
<p>• 真题卷、模拟卷、专项卷、冲刺卷全覆盖</p>`,
  重点:"测—评—练—改闭环，靶向突破薄弱点。",
  exercise:"阶段测评系统的核心流程是什么？"
},
{
  title:"化学方程式专项",
  content:`<h3>方程式专项模块</h3>
<p>• 书写规范：条件、气体/沉淀符号、离子方程式</p>
<p>• 配平：最小公倍数、奇偶法、观察法、氧化还原</p>
<p>• 分类记忆：无机、有机、离子、电极反应</p>
<p>• 智能批改、高考真题训练、易错纠正</p>`,
  重点:"方程式是化学核心，必须规范、熟练、会应用。",
  exercise:"列举四种常用化学方程式配平方法。"
},
{
  title:"实验模块",
  content:`<h3>化学实验学习中心</h3>
<p>• 3D虚拟实验室：危险实验零风险演练</p>
<p>• 实验视频：教材同步、高考高频实验</p>
<p>• 实验报告：自动记录数据、智能生成结论</p>
<p>• 安全规范、操作步骤、现象分析、物质检验</p>`,
  重点:"虚拟实验解决安全问题，强化高考实验题型能力。",
  exercise:"虚拟实验室的核心功能与优势是什么？"
},
{
  title:"新增趣味功能",
  content:`<h3>趣味创新模块</h3>
<p>• 每日一题、化学侦探、化学家故事</p>
<p>• 化学趣玩、互动元素周期表</p>
<p>• 趣味阅读、化学笔记、三人行学习</p>
<p>• 游戏化学习，激发兴趣，提升化学思维</p>`,
  重点:"趣味化+交互化，让化学学习更轻松高效。",
  exercise:"列举3个高中化学学习机趣味学习功能。"
},
{
  title:"分层学习体系",
  content:`<h3>三层分层学习模式</h3>
<p>• 基础模式：夯实基础、掌握核心知识点</p>
<p>• 拔高模式：突破重难点、强化解题能力</p>
<p>• 进阶模式：挑战压轴题、冲刺高考高分</p>
<h3>任务中心</h3>
<p>主线任务：教材同步、AI精准学、阶段测、专项突破</p>
<p>支线任务：趣味学习、能力拓展、日常练习</p>`,
  重点:"因材施教，分层递进，适配不同水平学生。",
  exercise:"分层学习分为哪三种模式？各自目标是什么？"
},
{
  title:"AI小助手（AI小飞飞）",
  content:`<h3>AI智能辅导助手</h3>
<p>• 24小时智能答疑、知识点深度讲解</p>
<p>• 定制学习计划：预习/单元/期中/期末/冲刺</p>
<p>• 作业批改、错题分析、推荐学习路径</p>
<p>• 新手引导、功能教程、使用指导</p>`,
  重点:"AI全程陪伴，答疑+计划+批改一站式服务。",
  exercise:"AI小助手能为学生提供哪些核心帮助？"
}
];

let myChart = null;
let currentGraphMode = 'tree';
let currentExpandDepth = 1;

function findNodePath(root, targetName, path = []) {
  if (root.name === targetName) return [...path, root];
  if (root.children) {
    for (let child of root.children) {
      const result = findNodePath(child, targetName, [...path, root]);
      if (result) return result;
    }
  }
  return null;
}

function renderGraph(containerId) {
  const dom = document.getElementById(containerId);
  if (!dom) return;
  if (myChart) myChart.dispose();
  myChart = echarts.init(dom);
  let option = {
    tooltip: {
      trigger: 'item',
      formatter: params => `<b>${params.data.name}</b><br/>${params.data.value||''}`
    },
    series: [{
      type: 'tree',
      data: [knowledgeGraph],
      top: '8%',left: '12%',bottom: '8%',right: '18%',
      symbolSize: 16,
      orient: 'RL',
      label: { position: 'left', fontSize:14, fontWeight:'bold' },
      leaves: { label: { position: 'right', fontSize:13 } },
      initialTreeDepth: currentExpandDepth,
      itemStyle: { color:'#0284c7', borderWidth:2 }
    }]
  };
  myChart.setOption(option);
  myChart.on('click', params => {
    const node = params.data;
    if (!node.children) showNodeDetail(node, []);
  });
  window.addEventListener('resize', ()=>myChart.resize());
}

function showNodeDetail(nodeData) {
  const detail = `
    <div class="node-detail">
      <h4>📌 ${nodeData.name}</h4>
      <p>${nodeData.value||'暂无详情'}</p>
    </div>
  `;
  const wrap = document.createElement('div');
  wrap.innerHTML = detail;
  document.querySelector('.section').appendChild(wrap);
}

function switchGraphMode(mode) {
  currentGraphMode = mode;
  renderGraph('graph-container');
}

function expandAll() { currentExpandDepth=10; renderGraph('graph-container'); }
function collapseAll() { currentExpandDepth=1; renderGraph('graph-container'); }

function go(index){
  const d = data[index];
  let html = `<div class="section"><h1>${d.title}</h1><h3>📖 内容阅读</h3>`;
  if (index === 1) {
    html += `
      <div class="graph-toolbar">
        <button class="active" onclick="switchGraphMode('tree')">🌳 树状视图</button>
        <button onclick="expandAll()">⬇️ 全部展开</button>
        <button onclick="collapseAll()">⬆️ 全部折叠</button>
      </div>
      <div id="graph-container"></div>
    `;
  } else {
    html += d.content;
  }
  html += `<h3>🎯 重难点标注</h3><div class="point">${d.重点}</div>
           <h3>📝 配套练习题</h3><div class="exercise">${d.exercise}</div></div>`;
  document.getElementById("main").innerHTML = html;
  document.querySelectorAll(".nav-item").forEach((item,i)=>{
    item.className = i===index ? "nav-item active" : "nav-item";
  });
  if (index === 1) setTimeout(()=>renderGraph('graph-container'),100);
}

function askAI(){
  const q = document.getElementById("ai-input").value.trim();
  const a = document.getElementById("answer");
  if (!q) { a.innerHTML="请输入问题"; return; }
  a.innerHTML="思考中...";
  setTimeout(()=>{
    a.innerHTML="lyy-学习机系统为你解答：你可以询问知识图谱、核心模块、AI精准学、方程式、实验、测评、分层学习、AI助手相关问题。";
  },500);
}

go(0);
</script>
</body>
</html>
