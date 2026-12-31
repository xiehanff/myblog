<script setup>
import { computed, ref } from 'vue'
import contentIndex from 'virtual:content-index'
import miniBuilderIcon from '../assets/minibuilder-icon.png'
import haxShotIcon from '../assets/hax-shot-icon.png'
import haxDownloadIcon from '../assets/hax-download-icon.png'
import haxDanmuIcon from '../assets/hax-danmu-icon.png'
import cliperIcon from '../assets/cliper-icon.png'
import plumePdfIcon from '../assets/plume-pdf-icon.png'
import haxPickIcon from '../assets/hax-pick-icon.png'
import lolWebIcon from '../assets/lol-web-icon.png'

const posts = ref(contentIndex.posts ?? [])

const postsSorted = computed(() =>
  [...posts.value].sort((a, b) => {
    const da = a.date ? new Date(a.date).getTime() : a.mtime
    const db = b.date ? new Date(b.date).getTime() : b.mtime
    return db - da
  }),
)

const latestPosts = computed(() => postsSorted.value.slice(0, 8))

const formatDate = (value) =>
  new Date(value).toLocaleDateString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
  })

const packages = [
  {
    name: 'mini_builder',
    href: 'https://github.com/xiehanff/mini_builder',
    meta: 'Flutter · 状态管理',
    platform: '全平台支持',
    description:
      '轻量级 Flutter 状态刷新工具：MiniNotifier 提供生命周期与按 id 局部刷新，MiniBuilder 按需重建，MiniProvider 深层注入控制器。',
    image: miniBuilderIcon,
    iconScale: 1,
  },
  {
    name: 'hax_danmu',
    href: 'https://github.com/xiehanff/HaxDanmu',
    meta: 'Flutter · 弹幕组件',
    platform: '全平台支持',
    description:
      '轨道式 Flutter 弹幕组件，引擎与渲染分离，支持发送、暂停、继续与清空，防追尾调度避免同轨碰撞，空闲时自动停止帧推进。',
    // 用仓库内资源（`src/assets/hax-danmu-icon.png`，从 HaxDanmu 的 `example/assets/icon.png`
    // 复制）：原先指向 GitHub raw，但 raw.githubusercontent.com 在很多网络下直连不通，
    // 图标就整片不显示。图标换了就从上游同路径重新复制覆盖。
    image: haxDanmuIcon,
    iconScale: 0.96,
  },
]

const projects = [
  {
    name: 'cliper',
    href: 'https://github.com/xiehanff/cliper',
    meta: 'Flutter · 剪切板',
    platform: 'macos/windows/linux',
    description:
      '常驻系统托盘的剪贴板历史管理器，自动记录文本、图片、链接与文件，智能识别 JSON 和网址，支持分组整理与拖拽归档，数据全部本地存储。',
    // 用仓库内资源（`src/assets/cliper-icon.png`，从 cliper 的 `assets/icon.png` 复制），
    // 避免依赖 raw.githubusercontent.com（多网络下直连不通）。
    image: cliperIcon,
    iconScale: 0.8,
  },
  {
    name: 'plume_pdf',
    href: 'https://github.com/xiehanff/plume-pdf',
    meta: 'Flutter · PDF',
    platform: 'macos/windows/linux/android/ios',
    description:
      '基于 Flutter + PDFium 的跨平台 PDF 阅读器，支持目录跳转、双页阅读与阅读主题，集成 DeepSeek AI 框选翻译、解释与流式多轮对话。',
    // 用仓库内资源（`src/assets/plume-pdf-icon.png`，从 plume-pdf 的 `assets/app_icon_128.png` 复制）。
    image: plumePdfIcon,
    iconScale: 1,
  },
  {
    name: 'hax_pick',
    href: 'https://github.com/xiehanff/hax_pick',
    meta: 'Swift · 划词助手',
    platform: 'macos',
    description:
      'macOS 划词效率工具：任意应用中拖选文本即弹出悬浮工具栏，调用 DeepSeek 执行翻译、解释、总结等 AI 动作，支持 Markdown 渲染与多轮追问。',
    // 用仓库内资源（`src/assets/hax-pick-icon.png`，从 hax_pick 的 `assets/app-icon.png` 复制）。
    image: haxPickIcon,
    iconScale: 1,
  },
  {
    name: 'hax_shot',
    href: 'https://github.com/xiehanff/hax_shot',
    meta: 'Flutter + Rust · 截图工具',
    platform: 'macos/windows/linux',
    description:
      '常驻系统托盘的桌面截图工具（macOS / Windows / Linux）：按下快捷键即可冻结画面并框选区域，除常见截图功能外，支持 AI 翻译与解释；Windows 提供安装包与解压即用的 ZIP。',
    // 用仓库内资源（`src/assets/hax-shot-icon.png`，从 hax_shot 的 512px Linux 图标复制）：
    // 之前指向 GitHub raw URL，但那要等 hax_shot push 新图标 + CDN 过期才生效，本地图会一直
    // 显示旧图标。图标换了就重新从 hax_shot/linux/icons/hicolor/512x512/ 复制覆盖。
    image: haxShotIcon,
    iconScale: 1,
  },
  {
    name: 'hax_download',
    href: 'https://github.com/xiehanff/hax_download',
    meta: '浏览器扩展 · 视频下载',
    platform: 'chrome/safari',
    description:
      '完全在浏览器本地运行的视频下载扩展，发现网页中的直接媒体文件与标准 HLS 视频，支持分片并发下载、清晰度选择、TS 转封装 MP4 与 AES-128 解密，媒体地址与数据不会离开本机。',
    // 用仓库内资源（`src/assets/hax-download-icon.png`，从 hax_download 的
    // `src/icons/icon128.png` 复制）：图标换了就重新复制覆盖。
    image: haxDownloadIcon,
    iconScale: 1,
  },
  {
    name: 'lol_web',
    href: 'https://github.com/xiehanff/lol_web',
    meta: 'TypeScript · 像素大乱斗',
    platform: 'web',
    description:
      '像素风格多人局域网 PvP 嚎哭深渊网页对战游戏，包含 26 位机制英雄、多人房间和独立训练场。',
    image: lolWebIcon,
    iconScale: 1,
  },
]
</script>

<template>
  <div class="main-column content-column">
      <section id="latest" class="card">
        <div class="section-head">
          <h2>Recent Updates</h2>
        </div>
        <ul class="post-list">
          <li v-for="post in latestPosts" :key="post.path">
            <router-link class="post-link" :to="`/post/${post.path}`">
              <article class="post">
                <div class="post-date">{{ formatDate(post.date || post.mtime) }}</div>
                <div>
                  <h3>{{ post.title }}</h3>
                </div>
              </article>
            </router-link>
          </li>
        </ul>
        <div class="more-link">
          <router-link to="/all">更多...</router-link>
        </div>
      </section>

      <section id="packages" class="card">
        <div class="section-head">
          <h2>Packages</h2>
          <a href="https://github.com/xiehanff?tab=repositories" target="_blank" rel="noreferrer" class="section-link">
            GitHub 主页
          </a>
        </div>
        <div class="project-grid">
          <a
            v-for="pkg in packages"
            :key="pkg.name"
            :href="pkg.href"
            target="_blank"
            rel="noreferrer"
            class="project-card"
          >
            <div class="project-head">
              <div class="project-icon" aria-hidden="true">
                <img
                  :src="pkg.image"
                  :alt="`${pkg.name} 图标`"
                  :style="{ transform: `scale(${pkg.iconScale ?? 1})` }"
                />
              </div>
              <h3 class="project-title">
                {{ pkg.name }}
              </h3>
            </div>
            <p class="project-description">
              {{ pkg.description }}
            </p>
            <span class="project-meta">
              {{ pkg.meta }} · {{ pkg.platform }}
            </span>
          </a>
        </div>
      </section>

      <section id="projects" class="card">
        <div class="section-head">
          <h2>Projects</h2>
          <a href="https://github.com/xiehanff?tab=repositories" target="_blank" rel="noreferrer" class="section-link">
            GitHub 主页
          </a>
        </div>
        <div class="project-grid">
          <a
            v-for="project in projects"
            :key="project.name"
            :href="project.href"
            target="_blank"
            rel="noreferrer"
            class="project-card"
          >
            <div class="project-head">
              <div class="project-icon" aria-hidden="true">
                <img
                  :src="project.image"
                  :alt="`${project.name} 图标`"
                  :style="{ transform: `scale(${project.iconScale ?? 1})` }"
                />
              </div>
              <h3 class="project-title">
                {{ project.name }}
              </h3>
            </div>
            <p class="project-description">
              {{ project.description }}
            </p>
            <span class="project-meta">
              {{ project.meta }} · {{ project.platform }}
            </span>
          </a>
        </div>
      </section>

      <section id="about" class="card about">
        <div>
          <h2>About</h2>
          <p class="about-name">hax</p>
          <p class="about-bio">
            Flutter / iOS Engineer
          </p>
          <p class="about-locate">
            Wuhan, China
          </p>
        </div>
        <div class="about-links">
          <a href="mailto:xiehanff@gmail.com">xiehanff@gmail.com</a>
          <a href="https://github.com/xiehanff" target="_blank" rel="noreferrer">
            github.com/xiehanff
          </a>
        </div>
      </section>
  </div>
</template>
