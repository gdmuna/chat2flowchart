<template>
    <main class="live-editor-shell">
        <header class="topbar">
            <div class="brand">
                <span class="brand-mark">M</span>
                <div>
                    <h1>Mermaid Live Editor</h1>
                    <p>{{ diagramMeta }}</p>
                </div>
            </div>

            <div class="toolbar">
                <select v-model="selectedSample" class="select select-sm toolbar-select" @change="loadSample">
                    <option v-for="sample in samples" :key="sample.id" :value="sample.id">
                        {{ sample.name }}
                    </option>
                </select>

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
                    <button class="btn btn-sm btn-ghost zoom-value" title="重置缩放" @click="fitZoom">{{ zoomPercent }}</button>
                    <button class="btn btn-sm btn-ghost icon-button" title="放大" @click="zoomIn">
                        <font-awesome-icon icon="fa-solid fa-plus" />
                    </button>
                </div>

                <div class="tool-group" aria-label="操作">
                    <button class="btn btn-sm btn-ghost icon-button" title="复制代码" @click="copyCode">
                        <font-awesome-icon icon="fa-solid fa-copy" />
                    </button>
                    <button class="btn btn-sm btn-ghost icon-button" title="下载 Mermaid 文件" @click="downloadSource">
                        <font-awesome-icon icon="fa-solid fa-file-code" />
                    </button>
                    <button class="btn btn-sm btn-ghost icon-button" title="下载 SVG" @click="downloadSvg">
                        <font-awesome-icon icon="fa-solid fa-download" />
                    </button>
                </div>

                <button class="btn btn-sm btn-primary" @click="renderDiagram">
                    <font-awesome-icon icon="fa-solid fa-rotate" />
                    Render
                </button>
            </div>
        </header>

        <section class="workspace">
            <aside class="editor-pane">
                <div class="pane-title">
                    <span>Code</span>
                    <span>{{ lineCount }} lines</span>
                </div>
                <textarea v-model="diagramCode" class="diagram-input" spellcheck="false" aria-label="Mermaid diagram source" @input="scheduleRender"></textarea>
            </aside>

            <section class="preview-pane">
                <div class="pane-title">
                    <span>Diagram</span>
                    <span v-if="renderError" class="state error">Syntax error</span>
                    <span v-else class="state success">{{ notice || 'Ready' }}</span>
                </div>

                <div ref="previewRef" class="preview-scroll" :class="{ dragging: isDragging }" @pointerdown="startPan" @pointermove="movePan" @pointerup="stopPan" @pointerleave="stopPan" @pointercancel="stopPan">
                    <div v-if="renderError" class="error-panel">
                        <strong>Mermaid render failed</strong>
                        <pre>{{ renderError }}</pre>
                    </div>
                    <div v-else class="diagram-stage" :style="diagramTransform" v-html="diagramSvg"></div>
                </div>
            </section>
        </section>
    </main>
</template>

<script>
import mermaid from 'mermaid';

const SAMPLE_DIAGRAMS = [
    {
        id: 'flowchart',
        name: 'Flowchart',
        code: `flowchart TD
    A[用户输入需求] --> B{内容是否清晰?}
    B -- 是 --> C[生成 Mermaid 草稿]
    B -- 否 --> D[补充问题]
    D --> A
    C --> E[实时预览]
    E --> F[导出 SVG]`
    },
    {
        id: 'sequence',
        name: 'Sequence',
        code: `sequenceDiagram
    participant U as User
    participant A as App
    participant M as Mermaid
    U->>A: 输入流程描述
    A->>M: render(code)
    M-->>A: SVG
    A-->>U: 展示图表`
    },
    {
        id: 'class',
        name: 'Class',
        code: `classDiagram
    class Editor {
        +String code
        +render()
        +download()
    }
    class Preview {
        +String svg
        +zoomIn()
        +zoomOut()
    }
    Editor --> Preview`
    }
];

export default {
    name: 'MainPage',
    data() {
        return {
            samples: SAMPLE_DIAGRAMS,
            selectedSample: SAMPLE_DIAGRAMS[0].id,
            theme: 'default',
            diagramCode: SAMPLE_DIAGRAMS[0].code,
            diagramSvg: '',
            renderError: '',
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
            notice: ''
        };
    },
    computed: {
        lineCount() {
            return this.diagramCode.split('\n').length;
        },
        diagramMeta() {
            return `${this.diagramCode.length} chars · ${this.theme} theme`;
        },
        zoomPercent() {
            return `${Math.round(this.zoom * 100)}%`;
        },
        diagramTransform() {
            return {
                transform: `translate(${this.pan.x}px, ${this.pan.y}px) scale(${this.zoom})`
            };
        }
    },
    mounted() {
        this.renderDiagram();
    },
    beforeUnmount() {
        window.clearTimeout(this.renderTimer);
        window.clearTimeout(this.noticeTimer);
    },
    methods: {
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

                const graphId = `mermaid-live-${Date.now()}-${currentRender}`;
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
        loadSample() {
            const sample = this.samples.find((item) => item.id === this.selectedSample);

            if (!sample) {
                return;
            }

            this.diagramCode = sample.code;
            this.fitZoom();
            this.renderDiagram();
        },
        zoomIn() {
            this.zoom = Math.min(2, Number((this.zoom + 0.1).toFixed(2)));
        },
        zoomOut() {
            this.zoom = Math.max(0.4, Number((this.zoom - 0.1).toFixed(2)));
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
.live-editor-shell {
    display: grid;
    grid-template-rows: 64px minmax(0, 1fr);
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: #f5f7fb;
    color: #172033;
}

.topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 18px;
    min-width: 0;
    padding: 0 18px;
    border-bottom: 1px solid #dde3ef;
    background: #ffffff;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 220px;
}

.brand-mark {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 34px;
    height: 34px;
    border-radius: 8px;
    background: #0f172a;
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
    width: 136px;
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
    grid-template-columns: minmax(360px, 43%) minmax(0, 1fr);
    min-height: 0;
}

.editor-pane,
.preview-pane {
    display: flex;
    min-width: 0;
    min-height: 0;
    flex-direction: column;
}

.editor-pane {
    border-right: 1px solid #d9deea;
    background: #111827;
}

.pane-title {
    display: flex;
    align-items: center;
    justify-content: space-between;
    min-height: 42px;
    padding: 0 16px;
    border-bottom: 1px solid rgba(148, 163, 184, 0.22);
    color: #98a2b3;
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
}

.preview-pane .pane-title {
    background: #ffffff;
}

.diagram-input {
    flex: 1;
    width: 100%;
    min-height: 0;
    resize: none;
    border: 0;
    outline: none;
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
    cursor: grab;
    touch-action: none;
    user-select: none;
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

@media (max-width: 980px) {
    .live-editor-shell {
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
        grid-template-rows: minmax(260px, 46%) minmax(0, 1fr);
    }

    .editor-pane {
        border-right: 0;
        border-bottom: 1px solid #d9deea;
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
    .diagram-input {
        padding: 14px;
    }
}
</style>
