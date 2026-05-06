<template>
    <main class="ai-flow-shell">
        <header class="topbar">
            <div class="brand">
                <span class="brand-mark">AI</span>
                <div>
                    <h1>Chat2Flowchart</h1>
                    <p>{{ headerMeta }}</p>
                </div>
            </div>

            <div class="toolbar">
                <select v-model="theme" class="select select-sm toolbar-select" @change="renderDiagram">
                    <option value="default">Default</option>
                    <option value="neutral">Neutral</option>
                    <option value="dark">Dark</option>
                    <option value="forest">Forest</option>
                    <option value="base">Base</option>
                </select>

                <div class="tool-group" aria-label="缩放">
                    <button class="btn btn-sm btn-ghost icon-button" title="缩小" @click="zoomOut">
                        <font-awesome-icon icon="fa-solid fa-minus" />
                    </button>
                    <button class="btn btn-sm btn-ghost zoom-value" title="重置视图" @click="fitZoom">{{ zoomPercent }}</button>
                    <button class="btn btn-sm btn-ghost icon-button" title="放大" @click="zoomIn">
                        <font-awesome-icon icon="fa-solid fa-plus" />
                    </button>
                </div>

                <div class="tool-group" aria-label="导出">
                    <button class="btn btn-sm btn-ghost icon-button" title="复制 Mermaid 代码" @click="copyCode">
                        <font-awesome-icon icon="fa-solid fa-copy" />
                    </button>
                    <button class="btn btn-sm btn-ghost icon-button" title="下载 Mermaid 文件" @click="downloadSource">
                        <font-awesome-icon icon="fa-solid fa-file-code" />
                    </button>
                    <button class="btn btn-sm btn-ghost icon-button" title="下载 SVG" @click="downloadSvg">
                        <font-awesome-icon icon="fa-solid fa-download" />
                    </button>
                </div>

                <button class="btn btn-sm btn-ghost" @click="openSettings">
                    <font-awesome-icon icon="fa-solid fa-gear" />
                    设置
                </button>
            </div>
        </header>

        <section class="workspace">
            <aside class="left-workbench">
                <section class="prompt-pane">
                    <div class="pane-title">
                        <span>自然语言需求</span>
                        <span :class="settingsStatusClass">{{ settingsStatus }}</span>
                    </div>

                    <textarea v-model="userPrompt" class="prompt-input" spellcheck="false" placeholder="描述你想要的流程图，例如：帮我画一个用户登录、校验 token、刷新 token、进入首页的流程图。"></textarea>

                    <div class="prompt-actions">
                        <button class="btn btn-primary generate-button" :disabled="isGenerating" @click="generateDiagram">
                            <font-awesome-icon :icon="isGenerating ? 'fa-solid fa-spinner' : 'fa-solid fa-wand-magic-sparkles'" :class="{ spinning: isGenerating }" />
                            {{ isGenerating ? '生成中' : '生成流程图' }}
                        </button>
                    </div>
                </section>

                <section class="code-pane">
                    <div class="pane-title">
                        <span>Mermaid 代码</span>
                        <span>{{ lineCount }} lines</span>
                    </div>
                    <textarea v-model="diagramCode" class="diagram-input" spellcheck="false" aria-label="Mermaid diagram source" @input="scheduleRender"></textarea>
                </section>
            </aside>

            <section class="preview-pane">
                <div class="pane-title">
                    <span>图表预览</span>
                    <span v-if="renderError" class="state error">语法错误</span>
                    <span v-else class="state success">{{ notice || 'Ready' }}</span>
                </div>

                <div ref="previewRef" class="preview-scroll" :class="{ dragging: isDragging }" @pointerdown="startPan" @pointermove="movePan" @pointerup="stopPan" @pointerleave="stopPan" @pointercancel="stopPan" @wheel.prevent="handlePreviewWheel">
                    <div v-if="renderError" class="error-panel">
                        <strong>Mermaid render failed</strong>
                        <pre>{{ renderError }}</pre>
                    </div>
                    <div v-else class="diagram-stage" :style="diagramTransform" v-html="diagramSvg"></div>
                </div>
            </section>
        </section>

        <dialog ref="settingsDialog" class="modal">
            <div class="modal-box settings-modal">
                <h2>LLM 接口设置</h2>
                <p class="settings-note">支持 OpenAI 兼容的 Chat Completions 接口。配置会保存在当前浏览器本地。</p>

                <label class="settings-field">
                    <span class="label-text">API 地址</span>
                    <input v-model.trim="llmConfig.apiBase" class="input input-bordered" placeholder="https://api.openai.com/v1" />
                </label>

                <label class="settings-field">
                    <span class="label-text">API 密钥</span>
                    <input v-model="llmConfig.apiKey" class="input input-bordered" type="password" placeholder="sk-..." autocomplete="off" />
                </label>

                <label class="settings-field">
                    <span class="label-text">模型名称</span>
                    <input v-model.trim="llmConfig.model" class="input input-bordered" placeholder="gpt-4o-mini" />
                </label>

                <div class="modal-action">
                    <button class="btn btn-ghost" @click="closeSettings">取消</button>
                    <button class="btn btn-primary" @click="saveSettings">保存</button>
                </div>
            </div>
            <form method="dialog" class="modal-backdrop">
                <button>close</button>
            </form>
        </dialog>
    </main>
</template>

<script>
import mermaid from 'mermaid';

const STORAGE_KEY = 'chat2flowchart.llmConfig';

const DEFAULT_DIAGRAM = `flowchart TD
    A[用户描述流程图需求] --> B[调用 LLM 生成 Mermaid]
    B --> C[代码写入左下角编辑器]
    C --> D[右侧实时渲染流程图]
    D --> E{是否满意?}
    E -- 是 --> F[导出 SVG 或 Mermaid 文件]
    E -- 否 --> A`;

export default {
    name: 'MainPage',
    data() {
        return {
            theme: 'default',
            userPrompt: '帮我画一个用户登录流程：用户输入账号密码，系统校验参数，调用登录接口，校验成功后保存 token 并进入首页，失败则提示错误。',
            diagramCode: DEFAULT_DIAGRAM,
            diagramSvg: '',
            renderError: '',
            generateError: '',
            renderTimer: null,
            noticeTimer: null,
            renderIndex: 0,
            zoom: 1,
            pan: {
                x: 0,
                y: 0
            },
            dragStart: {
                x: 0,
                y: 0
            },
            panStart: {
                x: 0,
                y: 0
            },
            isDragging: false,
            isGenerating: false,
            notice: '',
            llmConfig: {
                apiBase: '',
                apiKey: '',
                model: 'gpt-4o-mini'
            }
        };
    },
    computed: {
        lineCount() {
            return this.diagramCode.split('\n').length;
        },
        headerMeta() {
            return `${this.diagramCode.length} chars · ${this.theme} theme`;
        },
        zoomPercent() {
            return `${Math.round(this.zoom * 100)}%`;
        },
        diagramTransform() {
            return {
                transform: `translate(${this.pan.x}px, ${this.pan.y}px) scale(${this.zoom})`
            };
        },
        hasLlmConfig() {
            return Boolean(this.llmConfig.apiBase && this.llmConfig.apiKey && this.llmConfig.model);
        },
        settingsStatus() {
            if (this.generateError) {
                return this.generateError;
            }

            return this.hasLlmConfig ? 'LLM 已配置' : '请先配置 LLM';
        },
        settingsStatusClass() {
            return {
                state: true,
                success: this.hasLlmConfig && !this.generateError,
                error: !this.hasLlmConfig || Boolean(this.generateError)
            };
        }
    },
    mounted() {
        this.loadSettings();
        this.renderDiagram();
    },
    beforeUnmount() {
        window.clearTimeout(this.renderTimer);
        window.clearTimeout(this.noticeTimer);
    },
    methods: {
        openSettings() {
            this.$refs.settingsDialog?.showModal();
        },
        closeSettings() {
            this.$refs.settingsDialog?.close();
        },
        saveSettings() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(this.llmConfig));
            this.generateError = '';
            this.closeSettings();
            this.setNotice('Settings saved');
        },
        loadSettings() {
            const storedConfig = localStorage.getItem(STORAGE_KEY);

            if (!storedConfig) {
                return;
            }

            try {
                this.llmConfig = {
                    ...this.llmConfig,
                    ...JSON.parse(storedConfig)
                };
            } catch {
                localStorage.removeItem(STORAGE_KEY);
            }
        },
        async generateDiagram() {
            this.generateError = '';

            if (!this.hasLlmConfig) {
                this.generateError = '请先打开设置配置接口';
                this.openSettings();
                return;
            }

            if (!this.userPrompt.trim()) {
                this.generateError = '请输入流程图需求';
                return;
            }

            this.isGenerating = true;
            this.notice = 'Generating';

            try {
                const response = await fetch(this.getChatCompletionsUrl(), {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${this.llmConfig.apiKey}`
                    },
                    body: JSON.stringify({
                        model: this.llmConfig.model,
                        temperature: 0.2,
                        messages: [
                            {
                                role: 'system',
                                content: '你是一个 Mermaid 流程图生成器。只输出合法 Mermaid 代码，不要解释，不要使用 Markdown 代码块。优先使用 flowchart TD，节点文本使用中文，避免特殊符号导致 Mermaid 解析失败。'
                            },
                            {
                                role: 'user',
                                content: this.userPrompt
                            }
                        ]
                    })
                });

                if (!response.ok) {
                    const errorText = await response.text();
                    throw new Error(errorText || `LLM 请求失败：${response.status}`);
                }

                const data = await response.json();
                const content = data?.choices?.[0]?.message?.content || '';
                const mermaidCode = this.extractMermaidCode(content);

                if (!mermaidCode) {
                    throw new Error('模型没有返回 Mermaid 代码');
                }

                this.diagramCode = mermaidCode;
                this.fitZoom();
                await this.renderDiagram();
                this.setNotice('Generated');
            } catch (error) {
                this.generateError = error?.message || '生成失败，请检查接口配置';
                this.notice = '';
            } finally {
                this.isGenerating = false;
            }
        },
        getChatCompletionsUrl() {
            const base = this.llmConfig.apiBase.trim().replace(/\/+$/, '');

            if (base.endsWith('/chat/completions')) {
                return base;
            }

            if (base.endsWith('/v1')) {
                return `${base}/chat/completions`;
            }

            return `${base}/v1/chat/completions`;
        },
        extractMermaidCode(content) {
            const fencedMatch = content.match(/```(?:mermaid)?\s*([\s\S]*?)```/i);
            const rawCode = (fencedMatch?.[1] || content).trim();
            const diagramStart = rawCode.search(/^(flowchart|graph|sequenceDiagram|classDiagram|stateDiagram|erDiagram|journey|gantt|pie|mindmap|timeline)\b/im);

            if (diagramStart > 0) {
                return rawCode.slice(diagramStart).trim();
            }

            return rawCode;
        },
        scheduleRender() {
            window.clearTimeout(this.renderTimer);
            this.renderTimer = window.setTimeout(() => {
                this.renderDiagram();
            }, 220);
        },
        async renderDiagram() {
            window.clearTimeout(this.renderTimer);
            this.notice = 'Rendering';
            this.renderIndex += 1;

            const currentRender = this.renderIndex;

            try {
                mermaid.initialize({
                    startOnLoad: false,
                    securityLevel: 'strict',
                    theme: this.theme
                });

                const graphId = `mermaid-ai-${Date.now()}-${currentRender}`;
                const { svg } = await mermaid.render(graphId, this.diagramCode);

                if (currentRender !== this.renderIndex) {
                    return;
                }

                this.diagramSvg = svg;
                this.renderError = '';
                this.notice = 'Rendered';
            } catch (error) {
                if (currentRender !== this.renderIndex) {
                    return;
                }

                this.renderError = error?.message || 'Mermaid 渲染失败，请检查语法。';
                this.notice = '';
            }
        },
        zoomIn() {
            this.zoom = Math.min(2, Number((this.zoom + 0.1).toFixed(2)));
        },
        zoomOut() {
            this.zoom = Math.max(0.4, Number((this.zoom - 0.1).toFixed(2)));
        },
        handlePreviewWheel(event) {
            if (this.renderError) {
                return;
            }

            const previousZoom = this.zoom;
            const zoomDelta = event.deltaY > 0 ? -0.08 : 0.08;
            const nextZoom = Math.min(2.5, Math.max(0.3, Number((previousZoom + zoomDelta).toFixed(2))));

            if (nextZoom === previousZoom) {
                return;
            }

            const rect = event.currentTarget.getBoundingClientRect();
            const pointerX = event.clientX - rect.left - rect.width / 2;
            const pointerY = event.clientY - rect.top - rect.height / 2;
            const scaleRatio = nextZoom / previousZoom;

            this.pan = {
                x: pointerX - (pointerX - this.pan.x) * scaleRatio,
                y: pointerY - (pointerY - this.pan.y) * scaleRatio
            };
            this.zoom = nextZoom;
        },
        fitZoom() {
            this.zoom = 1;
            this.pan = {
                x: 0,
                y: 0
            };
        },
        startPan(event) {
            if (event.button !== 0 || this.renderError) {
                return;
            }

            this.isDragging = true;
            this.dragStart = {
                x: event.clientX,
                y: event.clientY
            };
            this.panStart = {
                x: this.pan.x,
                y: this.pan.y
            };
            event.currentTarget.setPointerCapture(event.pointerId);
        },
        movePan(event) {
            if (!this.isDragging) {
                return;
            }

            this.pan = {
                x: this.panStart.x + event.clientX - this.dragStart.x,
                y: this.panStart.y + event.clientY - this.dragStart.y
            };
        },
        stopPan(event) {
            if (!this.isDragging) {
                return;
            }

            this.isDragging = false;

            if (event.currentTarget.hasPointerCapture?.(event.pointerId)) {
                event.currentTarget.releasePointerCapture(event.pointerId);
            }
        },
        async copyCode() {
            await this.writeToClipboard(this.diagramCode);
            this.setNotice('Code copied');
        },
        downloadSource() {
            this.downloadFile('diagram.mmd', this.diagramCode, 'text/plain;charset=utf-8');
            this.setNotice('Source downloaded');
        },
        downloadSvg() {
            if (!this.diagramSvg || this.renderError) {
                this.setNotice('Render first');
                return;
            }

            this.downloadFile('diagram.svg', this.diagramSvg, 'image/svg+xml;charset=utf-8');
            this.setNotice('SVG downloaded');
        },
        downloadFile(filename, content, type) {
            const blob = new Blob([content], { type });
            const url = URL.createObjectURL(blob);
            const link = document.createElement('a');

            link.href = url;
            link.download = filename;
            link.click();
            URL.revokeObjectURL(url);
        },
        async writeToClipboard(value) {
            if (navigator.clipboard?.writeText) {
                await navigator.clipboard.writeText(value);
                return;
            }

            const input = document.createElement('textarea');
            input.value = value;
            input.setAttribute('readonly', '');
            input.style.position = 'fixed';
            input.style.opacity = '0';
            document.body.appendChild(input);
            input.select();
            document.execCommand('copy');
            document.body.removeChild(input);
        },
        setNotice(message) {
            this.notice = message;
            window.clearTimeout(this.noticeTimer);
            this.noticeTimer = window.setTimeout(() => {
                if (!this.renderError) {
                    this.notice = 'Ready';
                }
            }, 1600);
        }
    }
};
</script>

<style scoped>
.ai-flow-shell {
    display: grid;
    grid-template-rows: 64px minmax(0, 1fr);
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: #f4f6fa;
    color: #172033;
}

.topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 18px;
    min-width: 0;
    padding: 0 18px;
    border-bottom: 1px solid #d9e0ea;
    background: #ffffff;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 230px;
}

.brand-mark {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 34px;
    height: 34px;
    border-radius: 8px;
    background: #111827;
    color: #ffffff;
    font-weight: 800;
}

.brand h1 {
    margin: 0;
    font-size: 16px;
    font-weight: 800;
    line-height: 1.2;
}

.brand p {
    margin: 2px 0 0;
    color: #667085;
    font-size: 12px;
    line-height: 1.2;
}

.toolbar {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 8px;
    min-width: 0;
}

.toolbar-select {
    width: 132px;
    border-color: #d0d7e2;
    background: #ffffff;
}

.tool-group {
    display: flex;
    align-items: center;
    overflow: hidden;
    border: 1px solid #d0d7e2;
    border-radius: 8px;
    background: #ffffff;
}

.icon-button {
    width: 34px;
    min-height: 32px;
    border-radius: 0;
    padding: 0;
}

.zoom-value {
    width: 58px;
    min-height: 32px;
    border-radius: 0;
    padding: 0;
    color: #475467;
    font-size: 12px;
}

.workspace {
    display: grid;
    grid-template-columns: minmax(360px, 40%) minmax(0, 1fr);
    min-height: 0;
}

.left-workbench,
.preview-pane {
    display: flex;
    min-width: 0;
    min-height: 0;
    flex-direction: column;
}

.left-workbench {
    border-right: 1px solid #d9e0ea;
    background: #ffffff;
}

.prompt-pane,
.code-pane {
    display: flex;
    min-height: 0;
    flex-direction: column;
}

.prompt-pane {
    flex: 0 0 38%;
    border-bottom: 1px solid #d9e0ea;
}

.code-pane {
    flex: 1;
    background: #111827;
}

.pane-title {
    display: flex;
    align-items: center;
    justify-content: space-between;
    min-height: 42px;
    padding: 0 16px;
    border-bottom: 1px solid rgba(148, 163, 184, 0.24);
    color: #667085;
    font-size: 12px;
    font-weight: 800;
    text-transform: uppercase;
}

.code-pane .pane-title {
    color: #98a2b3;
}

.prompt-input,
.diagram-input {
    flex: 1;
    width: 100%;
    min-height: 0;
    resize: none;
    border: 0;
    outline: none;
}

.prompt-input {
    padding: 16px;
    background: #ffffff;
    color: #172033;
    font-size: 15px;
    line-height: 1.7;
}

.prompt-actions {
    display: flex;
    justify-content: flex-end;
    padding: 12px 16px;
    border-top: 1px solid #edf0f5;
}

.generate-button {
    min-width: 142px;
}

.diagram-input {
    padding: 18px;
    background: #111827;
    color: #e5e7eb;
    font-family: Consolas, Monaco, 'Courier New', monospace;
    font-size: 15px;
    line-height: 1.7;
    tab-size: 4;
}

.diagram-input::selection {
    background: #2563eb;
    color: #ffffff;
}

.preview-pane {
    background: #f8fafc;
}

.state {
    max-width: 240px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    text-transform: none;
}

.state.success {
    color: #15803d;
}

.state.error {
    color: #dc2626;
}

.preview-scroll {
    flex: 1;
    min-height: 0;
    overflow: auto;
    padding: 28px;
    background-color: #f8fafc;
    background-image: radial-gradient(circle, rgba(100, 116, 139, 0.32) 1px, transparent 1px);
    background-position: 0 0;
    background-size: 18px 18px;
    cursor: grab;
    touch-action: none;
    user-select: none;
    scrollbar-width: none;
    -ms-overflow-style: none;
}

.preview-scroll::-webkit-scrollbar {
    width: 0;
    height: 0;
    display: none;
}

.preview-scroll.dragging {
    cursor: grabbing;
}

.diagram-stage {
    display: flex;
    align-items: center;
    justify-content: center;
    width: max-content;
    min-width: 100%;
    min-height: 100%;
    transform-origin: center center;
    transition: transform 0.16s ease;
}

.diagram-stage :deep(svg) {
    max-width: none;
    height: auto;
    filter: drop-shadow(0 18px 40px rgba(15, 23, 42, 0.08));
    pointer-events: none;
}

.error-panel {
    max-width: 880px;
    margin: 0 auto;
    border: 1px solid #fecaca;
    border-radius: 8px;
    padding: 16px;
    background: #fff1f2;
    color: #991b1b;
}

.error-panel strong {
    display: block;
    margin-bottom: 10px;
    font-size: 14px;
}

.error-panel pre {
    margin: 0;
    overflow: auto;
    white-space: pre-wrap;
    font-family: Consolas, Monaco, 'Courier New', monospace;
    font-size: 13px;
    line-height: 1.6;
}

.settings-modal {
    max-width: 560px;
    padding: 28px;
}

.settings-modal h2 {
    margin: 0;
    font-size: 18px;
    font-weight: 800;
}

.settings-note {
    margin: 8px 0 18px;
    color: #667085;
    font-size: 13px;
    line-height: 1.6;
}

.settings-field {
    display: grid;
    grid-template-columns: 1fr;
    gap: 8px;
    margin-top: 14px;
}

.settings-field .input {
    width: 100%;
    height: 44px;
    border-color: #d0d5dd;
    background: #ffffff;
    font-size: 14px;
}

.label-text {
    color: #344054;
    font-size: 13px;
    font-weight: 700;
}

.modal-action {
    align-items: center;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 24px;
}

.spinning {
    animation: spin 0.8s linear infinite;
}

@keyframes spin {
    to {
        transform: rotate(360deg);
    }
}

@media (max-width: 980px) {
    .ai-flow-shell {
        grid-template-rows: auto minmax(0, 1fr);
    }

    .topbar {
        align-items: flex-start;
        flex-direction: column;
        padding: 12px;
    }

    .toolbar {
        width: 100%;
        justify-content: flex-start;
        flex-wrap: wrap;
    }

    .workspace {
        grid-template-columns: 1fr;
        grid-template-rows: minmax(440px, 54%) minmax(0, 1fr);
    }

    .left-workbench {
        border-right: 0;
        border-bottom: 1px solid #d9e0ea;
    }
}

@media (max-width: 560px) {
    .brand {
        min-width: 0;
    }

    .toolbar-select {
        width: calc(50% - 4px);
    }

    .tool-group {
        flex: 1;
        justify-content: center;
    }

    .preview-scroll,
    .diagram-input,
    .prompt-input {
        padding: 14px;
    }
}
</style>
