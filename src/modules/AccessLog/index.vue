/**
* Copyright(c) 2026 The Rainway AI Gateway (壬远AI网关) Authors.
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
* http: //www.apache.org/licenses/LICENSE-2.0
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* limitations under the License.
*/
<template>
  <div class="access-log-page">
    <div class="al-header">
      <Alert type="info" show-icon class="al-alert">
        <span class="al-alert-title">{{ $t('accessLog.desc') }}</span>
        <div slot="desc" class="al-alert-desc">
          {{ $t('accessLog.descDetail') }}
          <p v-if="isReadonly" class="al-readonly-hint">
            {{ $t('accessLog.readonlyHint') }}
          </p>
        </div>
      </Alert>
      <div v-has class="al-actions">
        <template v-if="editing">
          <Button class="al-action-btn" @click="onCancel">
            {{ $t('com.cancel') }}
          </Button>
          <Button
            class="al-action-btn"
            type="success"
            :loading="saving"
            @click="onSave"
          >
            {{ $t('com.save') }}
          </Button>
        </template>
        <Button v-else type="primary" @click="enterEdit">
          {{ $t('com.edit') }}
        </Button>
      </div>
    </div>
    <Alert v-if="errorMsg" type="error" show-icon class="al-error">
      {{ errorMsg }}
    </Alert>

    <Card :title="$t('accessLog.reqTitle')" class="form-card">
      <div v-if="!editing" class="al-view">
        <template v-if="config.req_headers.length">
          <Tag
            v-for="name in config.req_headers"
            :key="'req-' + name"
            color="primary"
            class="al-view-tag"
          >
            {{ name }}
          </Tag>
        </template>
        <span v-else class="al-empty">{{ $t('accessLog.reqEmpty') }}</span>
      </div>
      <div v-else>
        <div class="al-tags">
          <Tag
            v-for="(name, idx) in draft.req_headers"
            :key="'req-draft-' + idx + '-' + name"
            color="primary"
            closable
            class="al-view-tag"
            @on-close="removeHeader('req_headers', idx)"
          >
            {{ name }}
          </Tag>
          <span v-if="!draft.req_headers.length" class="al-empty">
            {{ $t('accessLog.reqEmpty') }}
          </span>
        </div>
        <div class="al-add-row">
          <Input
            v-model="newReqHeader"
            class="al-add-input"
            :placeholder="$t('accessLog.reqPlaceholder')"
            @on-enter="addHeader('req_headers')"
          />
          <Button
            type="primary"
            class="al-add-btn"
            @click="addHeader('req_headers')"
          >
            {{ $t('accessLog.add') }}
          </Button>
        </div>
        <p class="al-hint">{{ $t('accessLog.reqHint') }}</p>
      </div>
    </Card>

    <Card :title="$t('accessLog.resTitle')" class="form-card">
      <div v-if="!editing" class="al-view">
        <template v-if="config.res_headers.length">
          <Tag
            v-for="name in config.res_headers"
            :key="'res-' + name"
            color="primary"
            class="al-view-tag"
          >
            {{ name }}
          </Tag>
        </template>
        <span v-else class="al-empty">{{ $t('accessLog.resEmpty') }}</span>
      </div>
      <div v-else>
        <div class="al-tags">
          <Tag
            v-for="(name, idx) in draft.res_headers"
            :key="'res-draft-' + idx + '-' + name"
            color="primary"
            closable
            class="al-view-tag"
            @on-close="removeHeader('res_headers', idx)"
          >
            {{ name }}
          </Tag>
          <span v-if="!draft.res_headers.length" class="al-empty">
            {{ $t('accessLog.resEmpty') }}
          </span>
        </div>
        <div class="al-add-row">
          <Input
            v-model="newResHeader"
            class="al-add-input"
            :placeholder="$t('accessLog.resPlaceholder')"
            @on-enter="addHeader('res_headers')"
          />
          <Button
            type="primary"
            class="al-add-btn"
            @click="addHeader('res_headers')"
          >
            {{ $t('accessLog.add') }}
          </Button>
        </div>
        <p class="al-hint">{{ $t('accessLog.resHint') }}</p>
      </div>
    </Card>
  </div>
</template>

<script>
import store from '@/utils/store';
import { utf8ByteLength } from '@/utils/const';

// 服务端敏感头硬拒绝（大小写不敏感），前端先行拦截给出可读提示
const SENSITIVE_HEADERS = ['authorization', 'proxy-authorization'];
// RFC 7230 token 字符
const TOKEN_RE = /^[!#$%&'*+\-.^_`|~0-9A-Za-z]+$/;
const MAX_HEADER_BYTES = 128;

export default {
    name: 'AccessLog',
    data() {
        return {
            // GET access-log/config 的结果；缺省按 [] 处理
            config: {
                req_headers: [],
                res_headers: []
            },
            // 编辑态草稿：取消时丢弃，不影响 config
            draft: {
                req_headers: [],
                res_headers: []
            },
            editing: false,
            saving: false,
            errorMsg: '',
            newReqHeader: '',
            newResHeader: ''
        };
    },
    computed: {
        isReadonly() {
            return store.isReadonly();
        }
    },
    mounted() {
        this.fetchConfig();
    },
    methods: {
        fetchConfig() {
            return this.$request({
                url: 'access-log/config',
                method: 'get',
                openapi: true
            })
                .then(res => {
                    if (res && res.status === 200) {
                        const data = (res.data && res.data.Data) || {};
                        this.config = {
                            req_headers: (data.req_headers || []).slice(),
                            res_headers: (data.res_headers || []).slice()
                        };
                    } else if (res && !res.isSilent) {
                        this.$Message.error(this.$t('accessLog.loadFailed'));
                    }
                })
                .catch(() => {
                    this.$Message.error(this.$t('accessLog.loadFailed'));
                });
        },

        enterEdit() {
            this.draft = {
                req_headers: this.config.req_headers.slice(),
                res_headers: this.config.res_headers.slice()
            };
            this.newReqHeader = '';
            this.newResHeader = '';
            this.errorMsg = '';
            this.editing = true;
        },

        onCancel() {
            this.editing = false;
            this.errorMsg = '';
            this.newReqHeader = '';
            this.newResHeader = '';
        },

        removeHeader(field, index) {
            this.draft[field].splice(index, 1);
            this.errorMsg = '';
        },

        // 与 api-define access-log.md 逐条对齐：trim 非空、≤128 字节、RFC 7230 token 字符、敏感头拒绝
        validateHeaderName(raw) {
            const name = String(raw == null ? '' : raw).trim();
            if (!name) {
                return this.$t('accessLog.emptyName');
            }
            if (utf8ByteLength(name) > MAX_HEADER_BYTES) {
                return this.$t('accessLog.nameTooLong', { max: MAX_HEADER_BYTES });
            }
            if (!TOKEN_RE.test(name)) {
                return this.$t('accessLog.nameIllegalChars');
            }
            if (SENSITIVE_HEADERS.indexOf(name.toLowerCase()) !== -1) {
                return this.$t('accessLog.sensitiveHeader', { name });
            }
            return '';
        },

        addHeader(field) {
            const isReq = field === 'req_headers';
            const raw = isReq ? this.newReqHeader : this.newResHeader;
            const message = this.validateHeaderName(raw);
            if (message) {
                this.errorMsg = message;
                return;
            }
            const name = raw.trim();
            // 大小写不敏感判重：服务端按 CanonicalHeaderKey 归一后同样视为重复
            const duplicated = this.draft[field].some(
                item => String(item).toLowerCase() === name.toLowerCase()
            );
            if (duplicated) {
                this.errorMsg = this.$t('accessLog.duplicateHeader', {
                    name
                });
                return;
            }
            this.draft[field].push(name);
            if (isReq) {
                this.newReqHeader = '';
            } else {
                this.newResHeader = '';
            }
            this.errorMsg = '';
        },

        validateDraft() {
            const fields = [
                { key: 'req_headers', label: this.$t('accessLog.reqLabel') },
                { key: 'res_headers', label: this.$t('accessLog.resLabel') }
            ];
            for (let i = 0; i < fields.length; i++) {
                const list = this.draft[fields[i].key] || [];
                for (let j = 0; j < list.length; j++) {
                    const message = this.validateHeaderName(list[j]);
                    if (message) {
                        return `${fields[i].label}：${message}`;
                    }
                }
            }
            return '';
        },

        onSave() {
            const message = this.validateDraft();
            if (message) {
                this.errorMsg = message;
                return;
            }
            this.saving = true;
            this.$request({
                url: 'access-log/config',
                method: 'put',
                openapi: true,
                data: {
                    req_headers: this.draft.req_headers.slice(),
                    res_headers: this.draft.res_headers.slice()
                }
            })
                .then(res => {
                    if (res && res.status === 200) {
                        this.editing = false;
                        this.errorMsg = '';
                        this.$Message.success(this.$t('accessLog.saveSuccess'));
                        // 服务端按 CanonicalHeaderKey 归一存储：回读一次，展示归一后的名称
                        this.fetchConfig();
                    } else if (res && !res.isSilent) {
                        // 422 等已由拦截器给出字段级归因提示（isSilent）
                        this.$Message.error(this.$t('accessLog.saveFailed'));
                    }
                })
                .catch(() => {
                    this.$Message.error(this.$t('accessLog.saveFailed'));
                })
                .finally(() => {
                    this.saving = false;
                });
        }
    }
};
</script>

<style lang="less" scoped>
.access-log-page {
    .form-card {
        margin-bottom: 16px;
    }

    .al-header {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 16px;
        margin-bottom: 16px;
    }

    .al-alert {
        flex: 1;
    }

    .al-alert-title {
        font-weight: 600;
    }

    .al-alert-desc {
        line-height: 1.7;
    }

    .al-readonly-hint {
        margin: 8px 0 0;
        color: #808695;
        font-size: 12px;
    }

    .al-actions {
        display: flex;
        align-items: center;
        gap: 8px;
        flex-shrink: 0;
    }

    .al-action-btn + .al-action-btn {
        margin-left: 8px;
    }

    .al-error {
        margin-bottom: 16px;
    }

    .al-view {
        min-height: 24px;
    }

    .al-view-tag {
        margin: 0 8px 8px 0;
    }

    // 编辑态 tag 由容器 gap 控制间距，去掉右侧留白
    .al-tags .al-view-tag {
        margin: 0;
    }

    .al-empty {
        color: #c5c8ce;
        font-size: 13px;
    }

    .al-tags {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        gap: 8px;
        min-height: 32px;
        padding: 6px 8px;
        border: 1px solid #dcdee2;
        border-radius: 4px;
        background: #fff;
    }

    .al-add-row {
        display: flex;
        align-items: center;
        gap: 8px;
        margin-top: 8px;
    }

    .al-add-input {
        flex: 1;
    }

    .al-hint {
        margin: 8px 0 0;
        color: #808695;
        font-size: 12px;
        line-height: 1.7;
    }
}
</style>