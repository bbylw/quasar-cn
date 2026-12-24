<script setup lang="ts">
import { ref, onMounted } from 'vue'

const activeTab = ref('npm')
const activeCliTab = ref('npm')
const tabs = [
  { id: 'npm', label: 'npm', cmd: 'npm init quasar@latest' },
  { id: 'yarn', label: 'yarn', cmd: 'yarn create quasar' },
  { id: 'pnpm', label: 'pnpm', cmd: 'pnpm create quasar@latest' },
  { id: 'bun', label: 'bun', cmd: 'bun create quasar@latest' },
]

const cliTabs = [
  { id: 'npm', label: 'npm', cmd: 'npm i -g @quasar/cli@latest' },
  { id: 'yarn', label: 'yarn', cmd: 'yarn global add @quasar/cli@latest' },
  { id: 'pnpm', label: 'pnpm', cmd: 'pnpm add -g @quasar/cli@latest' },
  { id: 'bun', label: 'bun', cmd: 'bun install -g @quasar/cli@latest' },
]

const options = [
  { flag: '--template, -t', type: 'app|ae', desc: '项目类型：Quasar 应用或 App Extension', default: 'app' },
  { flag: '--preset', type: 'string[]', desc: '应用预设，可多次指定：typescript、sass、oxlint、eslint、i18n、pinia、fbr', default: '交互式选择' },
  { flag: '--name', type: 'string', desc: 'package.json 中的项目名称', default: '目录名' },
  { flag: '--product', type: 'string', desc: '应用显示名称（仅 app 模板）', default: '交互式选择' },
  { flag: '--author', type: 'string', desc: 'package.json 中的作者', default: '—' },
  { flag: '--install, -i', type: 'boolean|string', desc: '自动安装依赖，可直接指定包管理器', default: '交互式选择' },
  { flag: '--overwrite, -o', type: 'boolean', desc: '覆盖已存在的目标目录', default: 'false' },
  { flag: '--no-git', type: 'boolean', desc: '不初始化 Git 仓库', default: 'false' },
  { flag: '--defaults, -d', type: 'boolean', desc: '其余选项全部采用默认值', default: 'false' },
]

const commands = [
  { cmd: 'npm init quasar@latest', desc: '通过 create-quasar 创建项目' },
  { cmd: 'quasar dev', desc: '启动开发服务器（HMR）' },
  { cmd: 'quasar build', desc: '构建生产版本' },
  { cmd: 'quasar build -m ssr', desc: '构建 SSR 应用' },
  { cmd: 'quasar build -m pwa', desc: '构建 PWA 应用' },
  { cmd: 'quasar build -m capacitor -T android', desc: '构建 Android 应用' },
  { cmd: 'quasar build -m capacitor -T ios', desc: '构建 iOS 应用' },
  { cmd: 'quasar build -m electron', desc: '构建 Electron 桌面应用' },
  { cmd: 'quasar build -m bex', desc: '构建浏览器扩展' },
  { cmd: 'quasar new layout <name>', desc: '创建新布局组件' },
  { cmd: 'quasar new page <name>', desc: '创建新页面组件' },
  { cmd: 'quasar new component <name>', desc: '创建新 Vue 组件' },
  { cmd: 'quasar new store <name>', desc: '创建新 Pinia/Vuex store' },
]
</script>

<template>
  <div class="pt-20">
    <!-- ─── HERO ─── -->
    <section class="border-b border-[#262932]">
      <div class="max-w-[1400px] mx-auto px-6 py-16">
        <p class="eyebrow-accent mb-4 reveal" v-reveal>[ quick_start ]</p>
        <h1 class="text-4xl lg:text-5xl font-bold tracking-tighter text-[#f4f4f5] reveal" style="--i:1" v-reveal="1">
          快速开始
        </h1>
        <p class="mt-4 text-lg text-[#a1a1aa] max-w-[60ch] reveal" style="--i:2" v-reveal="2">
          从零到运行，不到两分钟。使用 create-quasar 创建项目，前提为 Node.js >= 22 LTS 与任意主流包管理器。
        </p>
      </div>
    </section>

    <!-- ─── 4 STEPS ─── -->
    <section class="border-b border-[#262932]">
      <div class="max-w-[1400px] mx-auto px-6 py-20">
        <div class="mb-12">
          <p class="eyebrow-accent mb-3">[ 01 / setup_flow ]</p>
          <h2 class="text-2xl font-bold tracking-tight text-[#f4f4f5]">四步流程</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Step 1: Create project -->
          <div class="p-6 rounded-lg bg-[#16181d] border border-[#262932]">
            <div class="flex items-center gap-3 mb-4">
              <span class="mono text-sm text-[#19a7a7] font-bold">01</span>
              <h3 class="text-base font-semibold text-[#f4f4f5]">创建项目</h3>
            </div>
            <p class="text-sm text-[#a1a1aa] mb-4 leading-relaxed">
              通过 create-quasar 交互式脚手架创建项目，可选 TypeScript、Sass、Oxlint/ESLint、i18n、Pinia 与文件名路由。
            </p>
            <!-- Tab switcher -->
            <div class="flex gap-1 mb-3 p-1 bg-[#0d0e11] rounded-md">
              <button
                v-for="tab in tabs"
                :key="tab.id"
                @click="activeTab = tab.id"
                class="px-3 py-1.5 text-xs font-medium rounded transition-colors"
                :class="activeTab === tab.id
                  ? 'bg-[#19a7a7] text-[#0d0e11]'
                  : 'text-[#71717a] hover:text-[#d4d4d8]'"
              >
                {{ tab.label }}
              </button>
            </div>
            <div class="terminal">
              <div class="terminal-bar">
                <span class="terminal-dot" style="background:#ff5f56"></span>
                <span class="terminal-dot" style="background:#ffbd2e"></span>
                <span class="terminal-dot" style="background:#27c93f"></span>
                <span class="ml-2 mono text-[11px] text-[#71717a]">~ create</span>
              </div>
              <pre v-pre class="p-4 text-[12px] leading-relaxed"><code><span style="color:#71717a">$</span> <span style="color:#e8b04e">{{ tabs.find(t => t.id === activeTab)?.cmd }}</span>

<span style="color:#e8b04e">?</span> Project name: <span style="color:#19a7a7">my-app</span>
<span style="color:#e8b04e">?</span> TypeScript: <span style="color:#19a7a7">Yes</span>
<span style="color:#e8b04e">?</span> Presets: <span style="color:#19a7a7">sass, oxlint, i18n, pinia</span>

<span style="color:#27c93f">✓</span> Project created!</code></pre>
            </div>
          </div>

          <!-- Step 2: Dev server -->
          <div class="p-6 rounded-lg bg-[#16181d] border border-[#262932]">
            <div class="flex items-center gap-3 mb-4">
              <span class="mono text-sm text-[#19a7a7] font-bold">02</span>
              <h3 class="text-base font-semibold text-[#f4f4f5]">启动开发</h3>
            </div>
            <p class="text-sm text-[#a1a1aa] mb-4 leading-relaxed">
              进入项目目录并运行 <code class="mono text-xs text-[#19a7a7]">npm run dev</code>（或安装全局 CLI 后用 <code class="mono text-xs text-[#19a7a7]">quasar dev</code>）。Vite HMR 毫秒级热更新，保存即见。
            </p>
            <div class="terminal">
              <div class="terminal-bar">
                <span class="terminal-dot" style="background:#ff5f56"></span>
                <span class="terminal-dot" style="background:#ffbd2e"></span>
                <span class="terminal-dot" style="background:#27c93f"></span>
                <span class="ml-2 mono text-[11px] text-[#71717a]">~ dev</span>
              </div>
              <pre v-pre class="p-4 text-[12px] leading-relaxed"><code><span style="color:#71717a">$</span> <span style="color:#19a7a7">cd</span> my-app
<span style="color:#71717a">$</span> npm run dev

<span style="color:#27c93f">✓</span> App ready in <span style="color:#e8b04e">1.2s</span>
<span style="color:#27c93f">✓</span> HMR active
<span style="color:#27c93f">✓</span> Local: <span style="color:#19a7a7">http://localhost:9000</span></code></pre>
            </div>
          </div>

          <!-- Step 3: Global CLI (optional) -->
          <div class="p-6 rounded-lg bg-[#16181d] border border-[#262932]">
            <div class="flex items-center gap-3 mb-4">
              <span class="mono text-sm text-[#19a7a7] font-bold">03</span>
              <h3 class="text-base font-semibold text-[#f4f4f5]">安装全局 CLI（可选）</h3>
            </div>
            <p class="text-sm text-[#a1a1aa] mb-4 leading-relaxed">
              需要直接在终端运行 Quasar 命令、启动本地服务或升级项目依赖时，可安装全局 CLI。
            </p>
            <div class="flex gap-1 mb-3 p-1 bg-[#0d0e11] rounded-md">
              <button
                v-for="tab in cliTabs"
                :key="tab.id"
                @click="activeCliTab = tab.id"
                class="px-3 py-1.5 text-xs font-medium rounded transition-colors"
                :class="activeCliTab === tab.id
                  ? 'bg-[#19a7a7] text-[#0d0e11]'
                  : 'text-[#71717a] hover:text-[#d4d4d8]'"
              >
                {{ tab.label }}
              </button>
            </div>
            <div class="terminal">
              <div class="terminal-bar">
                <span class="terminal-dot" style="background:#ff5f56"></span>
                <span class="terminal-dot" style="background:#ffbd2e"></span>
                <span class="terminal-dot" style="background:#27c93f"></span>
                <span class="ml-2 mono text-[11px] text-[#71717a]">~ install cli</span>
              </div>
              <pre v-pre class="p-4 text-[12px] leading-relaxed"><code><span style="color:#71717a">$</span> <span style="color:#e8b04e">{{ cliTabs.find(t => t.id === activeCliTab)?.cmd }}</span>

<span style="color:#27c93f">✓</span> @quasar/cli installed</code></pre>
            </div>
          </div>

          <!-- Step 4: Build -->
          <div class="p-6 rounded-lg bg-[#16181d] border border-[#262932]">
            <div class="flex items-center gap-3 mb-4">
              <span class="mono text-sm text-[#19a7a7] font-bold">04</span>
              <h3 class="text-base font-semibold text-[#f4f4f5]">构建部署</h3>
            </div>
            <p class="text-sm text-[#a1a1aa] mb-4 leading-relaxed">
              一行命令构建任意目标平台的生产版本。
            </p>
            <div class="terminal">
              <div class="terminal-bar">
                <span class="terminal-dot" style="background:#ff5f56"></span>
                <span class="terminal-dot" style="background:#ffbd2e"></span>
                <span class="terminal-dot" style="background:#27c93f"></span>
                <span class="ml-2 mono text-[11px] text-[#71717a]">~ build</span>
              </div>
              <pre v-pre class="p-4 text-[12px] leading-relaxed"><code><span style="color:#71717a">$</span> quasar build

<span style="color:#27c93f">✓</span> Build completed
<span style="color:#27c93f">✓</span> Output: <span style="color:#19a7a7">dist/spa</span>
<span style="color:#27c93f">✓</span> Size: <span style="color:#e8b04e">142 KB</span> (gzipped)</code></pre>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ─── CREATE OPTIONS ─── -->
    <section class="border-b border-[#262932]">
      <div class="max-w-[1400px] mx-auto px-6 py-20">
        <div class="mb-12">
          <p class="eyebrow-accent mb-3">[ 02 / create_options ]</p>
          <h2 class="text-2xl font-bold tracking-tight text-[#f4f4f5]">脚手架选项</h2>
        </div>

        <div class="overflow-x-auto rounded-lg border border-[#262932]">
          <table class="w-full">
            <thead>
              <tr class="bg-[#16181d] border-b border-[#262932]">
                <th class="text-left p-3.5 eyebrow">参数</th>
                <th class="text-left p-3.5 eyebrow">类型</th>
                <th class="text-left p-3.5 eyebrow">说明</th>
                <th class="text-left p-3.5 eyebrow">默认值</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(opt, i) in options"
                :key="opt.flag"
                :class="i % 2 === 0 ? 'bg-[#0d0e11]' : 'bg-[#0d0e11]/50'"
                class="border-b border-[#1e2028] last:border-0"
              >
                <td class="p-3.5"><code class="mono text-xs text-[#19a7a7]">{{ opt.flag }}</code></td>
                <td class="p-3.5"><code class="mono text-xs text-[#a1a1aa]">{{ opt.type }}</code></td>
                <td class="p-3.5 text-sm text-[#d4d4d8]">{{ opt.desc }}</td>
                <td class="p-3.5"><code class="mono text-xs text-[#71717a]">{{ opt.default }}</code></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ─── DIRECTORY STRUCTURE ─── -->
    <section class="border-b border-[#262932]">
      <div class="max-w-[1400px] mx-auto px-6 py-20">
        <div class="grid grid-cols-12 gap-8">
          <div class="col-span-12 lg:col-span-4">
            <p class="eyebrow-accent mb-3">[ 03 / project_structure ]</p>
            <h2 class="text-2xl font-bold tracking-tight text-[#f4f4f5] mb-4">目录结构</h2>
            <p class="text-sm text-[#a1a1aa] leading-relaxed">
              Quasar 项目结构遵循约定优于配置原则。每个目录有明确职责，
              CLI 自动识别并处理。
            </p>
          </div>
          <div class="col-span-12 lg:col-span-8">
            <div class="terminal">
              <div class="terminal-bar">
                <span class="terminal-dot" style="background:#ff5f56"></span>
                <span class="terminal-dot" style="background:#ffbd2e"></span>
                <span class="terminal-dot" style="background:#27c93f"></span>
                <span class="ml-2 mono text-[11px] text-[#71717a]">~/my-app</span>
              </div>
              <pre v-pre class="p-4 text-[12px] leading-relaxed"><code><span style="color:#e8b04e">my-app/</span>
├── <span style="color:#19a7a7">public/</span>            <span style="color:#71717a"># 静态资源 (favicon, robots.txt)</span>
├── <span style="color:#19a7a7">src/</span>
│   ├── <span style="color:#19a7a7">assets/</span>        <span style="color:#71717a"># 编译型资源 (images, fonts)</span>
│   ├── <span style="color:#19a7a7">boot/</span>          <span style="color:#71717a"># 启动文件 (axios, i18n)</span>
│   ├── <span style="color:#19a7a7">components/</span>    <span style="color:#71717a"># Vue 组件</span>
│   ├── <span style="color:#19a7a7">css/</span>           <span style="color:#71717a"># 全局样式</span>
│   ├── <span style="color:#19a7a7">layouts/</span>       <span style="color:#71717a"># 布局组件</span>
│   ├── <span style="color:#19a7a7">pages/</span>         <span style="color:#71717a"># 页面组件 (自动路由)</span>
│   ├── <span style="color:#19a7a7">router/</span>        <span style="color:#71717a"># 路由配置</span>
│   ├── <span style="color:#19a7a7">stores/</span>        <span style="color:#71717a"># Pinia stores</span>
│   └── <span style="color:#19a7a7">App.vue</span>        <span style="color:#71717a"># 根组件</span>
├── <span style="color:#e8b04e">quasar.config.ts</span>    <span style="color:#71717a"># Quasar 配置文件</span>
├── <span style="color:#e8b04e">package.json</span>
└── <span style="color:#e8b04e">tsconfig.json</span></code></pre>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ─── COMMANDS ─── -->
    <section class="border-b border-[#262932]">
      <div class="max-w-[1400px] mx-auto px-6 py-20">
        <div class="mb-12">
          <p class="eyebrow-accent mb-3">[ 04 / cli_commands ]</p>
          <h2 class="text-2xl font-bold tracking-tight text-[#f4f4f5]">常用命令</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
          <div
            v-for="(c, i) in commands"
            :key="c.cmd"
            class="flex items-center gap-4 p-3.5 rounded-md bg-[#16181d] border border-[#262932] hover:border-[#19a7a7]/30 transition-colors"
          >
            <code class="mono text-xs text-[#19a7a7] shrink-0 min-w-[220px]">{{ c.cmd }}</code>
            <span class="text-xs text-[#a1a1aa]">{{ c.desc }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ─── AI AGENTS / MCP ─── -->
    <section>
      <div class="max-w-[1400px] mx-auto px-6 py-20">
        <div class="grid grid-cols-12 gap-8">
          <div class="col-span-12 lg:col-span-4">
            <p class="eyebrow-accent mb-3">[ 05 / ai_agents ]</p>
            <h2 class="text-2xl font-bold tracking-tight text-[#f4f4f5] mb-4">AI 编程助手接入</h2>
            <p class="text-sm text-[#a1a1aa] leading-relaxed">
              <code class="mono text-xs text-[#19a7a7]">@quasar/mcp</code> 是一个 MCP 服务器，直接从项目 <code class="mono text-xs text-[#19a7a7]">node_modules</code> 读取与你当前版本完全一致的文档和组件 API，离线可用、无需在项目内安装依赖。要求 Quasar UI v2.33+（如使用 @quasar/app-vite 则需 v3.9+）。
            </p>
            <div class="mt-6 space-y-2">
              <div class="flex items-center gap-2 text-xs">
                <span class="w-1.5 h-1.5 rounded-full bg-[#27c93f]"></span>
                <span class="text-[#a1a1aa]">版本精准匹配，离线读取</span>
              </div>
              <div class="flex items-center gap-2 text-xs">
                <span class="w-1.5 h-1.5 rounded-full bg-[#27c93f]"></span>
                <span class="text-[#a1a1aa]">按需返回单个章节或 API 成员，节省 Token</span>
              </div>
              <div class="flex items-center gap-2 text-xs">
                <span class="w-1.5 h-1.5 rounded-full bg-[#27c93f]"></span>
                <span class="text-[#a1a1aa]">随依赖升级自动跟进文档与更新提示</span>
              </div>
            </div>
            <a
              href="https://quasar.dev/start/ai-agents"
              target="_blank"
              rel="noopener"
              class="mt-6 inline-flex items-center gap-2 text-sm font-medium text-[#19a7a7] hover:gap-3 transition-all"
            >
              官方 AI Agents 指南 →
            </a>
          </div>
          <div class="col-span-12 lg:col-span-8">
            <div class="terminal">
              <div class="terminal-bar">
                <span class="terminal-dot" style="background:#ff5f56"></span>
                <span class="terminal-dot" style="background:#ffbd2e"></span>
                <span class="terminal-dot" style="background:#27c93f"></span>
                <span class="ml-2 mono text-[11px] text-[#71717a]">.mcp.json</span>
              </div>
              <pre v-pre class="p-4 text-[12px] leading-relaxed"><code>{
  <span style="color:#a5d6ff">"mcpServers"</span>: {
    <span style="color:#a5d6ff">"quasar"</span>: {
      <span style="color:#a5d6ff">"command"</span>: <span style="color:#e8b04e">"npx"</span>,
      <span style="color:#a5d6ff">"args"</span>: [<span style="color:#e8b04e">"-y"</span>, <span style="color:#e8b04e">"--fetch-retries=0"</span>, <span style="color:#e8b04e">"@quasar/mcp@latest"</span>]
    }
  }
}</code></pre>
            </div>
            <div class="mt-3 grid grid-cols-2 sm:grid-cols-3 gap-2">
              <div
                v-for="tool in ['list_pages', 'search_docs', 'get_page', 'list_api', 'get_api', 'check_updates']"
                :key="tool"
                class="px-3 py-2 rounded-md bg-[#16181d] border border-[#262932] mono text-[11px] text-[#a1a1aa]"
              >
                {{ tool }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
