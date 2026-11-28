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
  <div>
    <Form
      label-position="top"
      ref="formData"
      :model="formData"
      :rules="ruleValidate"
      @submit.native.prevent
    >
      <Card
        :title="$t('gatewayConfig.modelServiceConfig')"
        class="llm-section-card"
      >
        <FormItem prop="provider">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.ownedProvider') }}
            <Tooltip placement="top" transfer max-width="320">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.ownedProviderTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <el-select
            v-model="formData.provider"
            filterable
            size="small"
            :loading="providerNamesLoading"
            @change="onProviderChange"
          >
            <el-option
              v-for="item in providerNames"
              :key="item"
              :label="item"
              :value="item"
            />
          </el-select>
        </FormItem>
        <FormItem prop="models">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.forwardModels') }}
            <Tooltip placement="top" transfer max-width="320">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.forwardModelsTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <el-select
            v-model="formData.models"
            style="width: 100%;"
            size="small"
            multiple
            clearable
            filterable
            :disabled="!formData.provider || providerDetailLoading"
            @change="onForwardModelsChange"
          >
            <el-option
              v-if="providerModels.length && !allModelsSelected"
              key="__select_all_models__"
              class="forward-models-select-all"
              :label="$t('gatewayConfig.selectAll')"
              :value="selectAllModelsMarker"
            />
            <el-option
              v-for="item in providerModels"
              :key="item"
              :value="item"
              :label="item"
            />
          </el-select>
        </FormItem>
        <FormItem prop="strip_prefix">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.stripPrefix') }}
            <Tooltip placement="top" transfer max-width="320">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.stripPrefixTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <i-switch v-model="formData.strip_prefix" />
        </FormItem>
        <FormItem v-if="formData.strip_prefix" prop="match_prefix">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.matchPrefix') }}
            <Tooltip placement="top" transfer max-width="320">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.matchPrefixTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <Input
            v-model="formData.match_prefix"
            :placeholder="$t('gatewayConfig.matchPrefixPlaceholder')"
          />
        </FormItem>
        <FormItem prop="price_miss_action">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.priceMissAction') }}
            <Tooltip placement="top" transfer max-width="320">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.priceMissActionTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <Select
            v-model="formData.price_miss_action"
            style="width: 100%;"
            size="small"
          >
            <Option value="fallback_chat">
              {{ $t('gatewayConfig.priceMissActionFallbackChat') }}
            </Option>
            <Option value="bill_zero">
              {{ $t('gatewayConfig.priceMissActionBillZero') }}
            </Option>
            <Option value="reject">
              {{ $t('gatewayConfig.priceMissActionReject') }}
            </Option>
          </Select>
        </FormItem>
        <FormItem prop="ensure_reasoning_content">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.ensureReasoningContent') }}
            <Tooltip placement="top" transfer max-width="320">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.ensureReasoningContentTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <Select
            v-model="formData.ensure_reasoning_content"
            style="width: 100%;"
            size="small"
            multiple
          >
            <Option value="openai">openai</Option>
            <Option value="anthropic">anthropic</Option>
          </Select>
        </FormItem>
        <FormItem prop="max_concurrency_per_key">
          <span slot="label" class="provider-label">
            {{ $t('gatewayConfig.maxConcurrencyPerKey') }}
            <Tooltip placement="top" transfer max-width="360">
              <div slot="content" class="provider-tip-content">
                {{ $t('gatewayConfig.maxConcurrencyPerKeyTip') }}
              </div>
              <Icon type="ios-help-circle-outline" class="provider-help-icon" />
            </Tooltip>
          </span>
          <InputNumber
            v-model="formData.max_concurrency_per_key"
            :min="0"
            :step="1"
            :precision="0"
            style="width: 100%;"
            size="small"
            :placeholder="$t('gatewayConfig.maxConcurrencyPerKeyPlaceholder')"
          />
        </FormItem>
      </Card>

      <Card :title="$t('gatewayConfig.modelRedirect')" class="llm-section-card">
        <FormItem prop="model_mappings">
          <table>
            <thead>
              <tr>
                <th>{{ $t('gatewayConfig.originalModelName') }}</th>
                <th>{{ $t('gatewayConfig.backendModelName') }}</th>
                <th>{{ $t('com.operation') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(model, index) in formData.model_mappings"
                :key="index"
              >
                <td>
                  <Input
                    v-model="model.source_model"
                    :placeholder="$t('gatewayConfig.enterOriginalModelName')"
                  />
                </td>
                <td>
                  <Select
                    v-model="model.target_model"
                    :placeholder="$t('gatewayConfig.selectTargetModel')"
                    @on-change="value => changeMappingTarget(index, value)"
                  >
                    <Option
                      v-for="(item, idx) in formData.models"
                      :value="item"
                      :key="idx"
                      >{{ item }}</Option
                    >
                  </Select>
                </td>
                <td>
                  <Button
                    type="error"
                    size="small"
                    @click="removeModelMapping(index)"
                  >
                    {{ $t('com.del') }}
                  </Button>
                </td>
              </tr>
            </tbody>
          </table>
          <Button
            class="mt20"
            size="small"
            type="primary"
            @click="addModelRedirect"
          >
            {{ $t('gatewayConfig.add') }}
          </Button>
        </FormItem>
      </Card>

      <Card
        :title="$t('gatewayConfig.serviceAuthKeys')"
        class="llm-section-card"
      >
        <FormItem prop="keys">
          <table class="keys-table">
            <thead>
              <tr>
                <th>{{ $t('gatewayConfig.providerKey') }}</th>
                <th style="width: 120px;">
                  {{ $t('gatewayConfig.keyWeight') }}
                </th>
                <th style="width: 80px;">{{ $t('com.operation') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(keyItem, index) in formData.keys"
                :key="`key-${index}`"
              >
                <td>
                  <FormItem
                    :prop="`keys.${index}.name`"
                    :rules="keyNameRules(index)"
                    class="inline-form-item"
                  >
                    <Select
                      v-model="keyItem.name"
                      :placeholder="$t('gatewayConfig.providerKeyPlaceholder')"
                      :disabled="!formData.provider || providerDetailLoading"
                      @on-change="validateKeysState"
                    >
                      <Option
                        v-for="item in availableProviderKeys(index)"
                        :key="item.name"
                        :value="item.name"
                        >{{ item.name }}</Option
                      >
                    </Select>
                  </FormItem>
                </td>
                <td>
                  <FormItem
                    :prop="`keys.${index}.weight`"
                    :rules="keyWeightRules(index)"
                    class="inline-form-item"
                  >
                    <InputNumber
                      v-model="keyItem.weight"
                      :min="0"
                      :max="100"
                      :precision="0"
                      style="width: 100%;"
                      @on-change="validateKeysState"
                    />
                  </FormItem>
                </td>
                <td>
                  <Button type="error" size="small" @click="removeKey(index)">
                    {{ $t('com.del') }}
                  </Button>
                </td>
              </tr>
            </tbody>
          </table>
          <Button class="mt20" size="small" type="primary" @click="addKey">
            + {{ $t('gatewayConfig.addKey') }}
          </Button>
        </FormItem>
      </Card>

      <Card :title="$t('gatewayConfig.keyPolicy')" class="llm-section-card">
        <div class="llm-form-grid">
          <div class="llm-form-grid-item">
            <FormItem
              :label="$t('gatewayConfig.keyPolicyStrategy')"
              prop="key_policy.strategy"
            >
              <Select v-model="formData.key_policy.strategy">
                <Option value="weighted_random">weighted_random</Option>
              </Select>
            </FormItem>
          </div>
          <div class="llm-form-grid-item">
            <FormItem
              :label="$t('gatewayConfig.keyPolicyMaxRetries')"
              prop="key_policy.max_retries"
            >
              <InputNumber
                v-model="formData.key_policy.max_retries"
                :min="0"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
          <div class="llm-form-grid-item">
            <FormItem
              :label="$t('gatewayConfig.keyPolicyRetryBackoffInitial')"
              prop="key_policy.retry_backoff_initial"
            >
              <InputNumber
                v-model="formData.key_policy.retry_backoff_initial"
                :min="0"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
          <div class="llm-form-grid-item">
            <FormItem
              :label="$t('gatewayConfig.keyPolicyRetryBackoffMax')"
              prop="key_policy.retry_backoff_max"
            >
              <InputNumber
                v-model="formData.key_policy.retry_backoff_max"
                :min="0"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
        </div>
      </Card>

      <Card :title="$t('gatewayConfig.keyAffinity')" class="llm-section-card">
        <div class="llm-form-grid">
          <div class="llm-form-grid-item">
            <FormItem prop="key_affinity.enabled">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.keyAffinityEnabled') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.keyAffinityEnabledTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <el-select v-model="formData.key_affinity.enabled" size="small">
                <el-option :value="false" :label="$t('com.deactivate')" />
                <el-option :value="true" :label="$t('com.enable')" />
              </el-select>
            </FormItem>
          </div>
          <div v-if="formData.key_affinity.enabled" class="llm-form-grid-item">
            <FormItem
              :label="$t('gatewayConfig.keyAffinityRedisPrefix')"
              prop="key_affinity.redis_prefix"
            >
              <Input
                v-model="formData.key_affinity.redis_prefix"
                :placeholder="$t('gatewayConfig.keyAffinityRedisPrefixPlaceholder')"
              />
            </FormItem>
          </div>
          <div v-if="formData.key_affinity.enabled" class="llm-form-grid-item">
            <FormItem
              :label="$t('gatewayConfig.keyAffinityTtl')"
              prop="key_affinity.ttl"
            >
              <InputNumber
                v-model="formData.key_affinity.ttl"
                :min="1"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
          <div v-if="formData.key_affinity.enabled" class="llm-form-grid-item">
            <FormItem prop="key_affinity.penalty_enable">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.keyAffinityPenalty') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.keyAffinityPenaltyTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <el-select
                v-model="formData.key_affinity.penalty_enable"
                size="small"
              >
                <el-option :value="false" :label="$t('com.deactivate')" />
                <el-option :value="true" :label="$t('com.enable')" />
              </el-select>
            </FormItem>
          </div>
          <div
            v-if="formData.key_affinity.enabled && formData.key_affinity.penalty_enable"
            class="llm-form-grid-item"
          >
            <FormItem prop="key_affinity.penalty_ttl_429">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.keyAffinityPenaltyTtl429') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.keyAffinityPenaltyTtl429Tip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <InputNumber
                v-model="formData.key_affinity.penalty_ttl_429"
                :min="10"
                :max="600"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
          <div
            v-if="formData.key_affinity.enabled && formData.key_affinity.penalty_enable"
            class="llm-form-grid-item"
          >
            <FormItem prop="key_affinity.penalty_ttl_auth">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.keyAffinityPenaltyTtlAuth') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.keyAffinityPenaltyTtlAuthTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <InputNumber
                v-model="formData.key_affinity.penalty_ttl_auth"
                :min="60"
                :max="1800"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
        </div>
      </Card>

      <Card
        :title="$t('gatewayConfig.normalizeUpstreamError')"
        class="llm-section-card"
      >
        <div class="llm-form-grid">
          <div class="llm-form-grid-item">
            <FormItem prop="normalize_upstream_error.enabled">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.normalizeEnabled') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.normalizeEnabledTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <i-switch v-model="formData.normalize_upstream_error.enabled" />
            </FormItem>
          </div>
          <div class="llm-form-grid-item">
            <FormItem prop="normalize_upstream_error.stream_enabled">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.normalizeStreamEnabled') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.normalizeStreamEnabledTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <i-switch
                v-model="formData.normalize_upstream_error.stream_enabled"
              />
            </FormItem>
          </div>
          <div class="llm-form-grid-item">
            <FormItem prop="normalize_upstream_error.redact_secrets">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.normalizeRedactSecrets') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.normalizeRedactSecretsTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <i-switch
                v-model="formData.normalize_upstream_error.redact_secrets"
              />
            </FormItem>
          </div>
          <div
            v-if="formData.normalize_upstream_error.enabled"
            class="llm-form-grid-item"
          >
            <FormItem prop="normalize_upstream_error.unrecognized_action">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.normalizeUnrecognizedAction') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.normalizeUnrecognizedActionTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <Select
                v-model="
                  formData.normalize_upstream_error.unrecognized_action
                "
              >
                <Option value="passthrough">{{
                  $t('gatewayConfig.normalizePassthrough')
                }}</Option>
                <Option value="rewrite_generic">{{
                  $t('gatewayConfig.normalizeRewriteGeneric')
                }}</Option>
              </Select>
            </FormItem>
          </div>
          <div
            v-if="formData.normalize_upstream_error.enabled"
            class="llm-form-grid-item"
          >
            <FormItem prop="normalize_upstream_error.max_body_bytes">
              <span slot="label" class="provider-label">
                {{ $t('gatewayConfig.normalizeMaxBodyBytes') }}
                <Tooltip placement="top" transfer max-width="320">
                  <div slot="content" class="provider-tip-content">
                    {{ $t('gatewayConfig.normalizeMaxBodyBytesTip') }}
                  </div>
                  <Icon
                    type="ios-help-circle-outline"
                    class="provider-help-icon"
                  />
                </Tooltip>
              </span>
              <InputNumber
                v-model="formData.normalize_upstream_error.max_body_bytes"
                :min="0"
                :max="4194304"
                :precision="0"
                style="width: 100%;"
              />
            </FormItem>
          </div>
        </div>
      </Card>

      <Card
        :title="$t('gatewayConfig.balanceModeConfig')"
        class="llm-section-card"
      >
        <Row :gutter="24">
          <Col span="12">
            <FormItem
              :label="$t('gatewayConfig.balanceMode')"
              prop="balance_mode"
            >
              <Select
                v-model="formData.balance_mode"
                @on-change="onBalanceModeChange"
              >
                <Option value="WRR">{{ $t('gatewayConfig.wrr') }}</Option>
                <Option value="EPP">{{ $t('gatewayConfig.epp') }}</Option>
              </Select>
            </FormItem>
          </Col>
        </Row>
        <template v-if="formData.balance_mode === 'EPP'">
          <div class="llm-form-grid">
            <div class="llm-form-grid-item">
              <FormItem prop="epp_config.load_profile">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.loadProfile') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.loadProfileTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <Select v-model="formData.epp_config.load_profile">
                  <Option
                    value="queue-first"
                    >{{ $t('gatewayConfig.loadProfileQueueFirst') }}</Option
                  >
                  <Option
                    value="balanced"
                    >{{ $t('gatewayConfig.loadProfileBalanced') }}</Option
                  >
                  <Option
                    value="kv-first"
                    >{{ $t('gatewayConfig.loadProfileKvFirst') }}</Option
                  >
                </Select>
              </FormItem>
            </div>
            <div class="llm-form-grid-item">
              <FormItem prop="epp_config.affinity">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.affinity') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.affinityTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <Select v-model="formData.epp_config.affinity">
                  <Option
                    value="off"
                    >{{ $t('gatewayConfig.affinityOff') }}</Option
                  >
                  <Option
                    value="low"
                    >{{ $t('gatewayConfig.affinityLow') }}</Option
                  >
                  <Option
                    value="medium"
                    >{{ $t('gatewayConfig.affinityMedium') }}</Option
                  >
                  <Option
                    value="high"
                    >{{ $t('gatewayConfig.affinityHigh') }}</Option
                  >
                </Select>
              </FormItem>
            </div>
            <div
              v-if="formData.epp_config.affinity !== 'off'"
              class="llm-form-grid-item"
            >
              <FormItem prop="epp_config.prefix_cache_affinity">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.prefixCacheAffinity') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.prefixCacheAffinityTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <i-switch v-model="formData.epp_config.prefix_cache_affinity" />
              </FormItem>
            </div>
            <div
              v-if="formData.epp_config.affinity !== 'off'"
              class="llm-form-grid-item"
            >
              <FormItem prop="epp_config.session_affinity_enabled">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.sessionAffinity') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.sessionAffinityTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <i-switch
                  v-model="formData.epp_config.session_affinity_enabled"
                />
              </FormItem>
            </div>
            <div class="llm-form-grid-item">
              <FormItem
                :label="$t('gatewayConfig.kvCacheUtilizationMax')"
                prop="epp_config.kv_cache_utilization_max"
              >
                <InputNumber
                  v-model="formData.epp_config.kv_cache_utilization_max"
                  :min="0.01"
                  :max="1"
                  :step="0.05"
                  style="width: 100%;"
                />
              </FormItem>
            </div>
            <div v-if="showSessionAffinityHeader" class="llm-form-grid-item">
              <FormItem
                :label="$t('gatewayConfig.sessionAffinityHeader')"
                prop="epp_config.session_affinity_header"
              >
                <Input
                  v-model="formData.epp_config.session_affinity_header"
                  :placeholder="$t('gatewayConfig.sessionAffinityHeaderPlaceholder')"
                />
              </FormItem>
            </div>
            <div class="llm-form-grid-item">
              <FormItem prop="epp_config.waiting_queue_max">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.waitingQueueMax') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.waitingQueueMaxTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <InputNumber
                  v-model="formData.epp_config.waiting_queue_max"
                  :min="0"
                  :precision="0"
                  style="width: 100%;"
                />
              </FormItem>
            </div>
            <div class="llm-form-grid-item">
              <FormItem prop="epp_config.running_requests_max">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.runningRequestsMax') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.runningRequestsMaxTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <InputNumber
                  v-model="formData.epp_config.running_requests_max"
                  :min="0"
                  :precision="0"
                  style="width: 100%;"
                />
              </FormItem>
            </div>
            <div class="llm-form-grid-item">
              <FormItem prop="epp_config.fallback_on_empty">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.fallbackOnEmpty') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.fallbackOnEmptyTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <i-switch v-model="formData.epp_config.fallback_on_empty" />
              </FormItem>
            </div>
            <div class="llm-form-grid-item">
              <FormItem prop="epp_config.metrics_staleness_threshold_ms">
                <span slot="label" class="provider-label">
                  {{ $t('gatewayConfig.metricsStalenessThresholdMs') }}
                  <Tooltip placement="top" transfer max-width="320">
                    <div slot="content" class="provider-tip-content">
                      {{ $t('gatewayConfig.metricsStalenessThresholdMsTip') }}
                    </div>
                    <Icon
                      type="ios-help-circle-outline"
                      class="provider-help-icon"
                    />
                  </Tooltip>
                </span>
                <InputNumber
                  v-model="formData.epp_config.metrics_staleness_threshold_ms"
                  :min="1"
                  :precision="0"
                  style="width: 100%;"
                />
              </FormItem>
            </div>
          </div>

          <Card
            :title="$t('gatewayConfig.flowControl')"
            class="llm-section-card"
            style="margin-top:12px;"
          >
            <Row :gutter="24">
              <Col span="12">
                <FormItem
                  :label="$t('gatewayConfig.maxRequests')"
                  prop="epp_config.flow_control.max_requests"
                >
                  <Select v-model="maxRequestsMode">
                    <Option
                      value="unlimited"
                      >{{ $t('gatewayConfig.maxRequestsUnlimited') }}</Option
                    >
                    <Option
                      value="limited"
                      >{{ $t('gatewayConfig.maxRequestsLimited') }}</Option
                    >
                  </Select>
                  <InputNumber
                    v-if="maxRequestsMode === 'limited'"
                    v-model="formData.epp_config.flow_control.max_requests"
                    :min="1"
                    :precision="0"
                    style="width: 100%; margin-top: 8px;"
                  />
                </FormItem>
              </Col>
              <Col span="12">
                <FormItem
                  :label="$t('gatewayConfig.queueTtl')"
                  prop="epp_config.flow_control.queue_ttl"
                >
                  <InputNumber
                    v-model="formData.epp_config.flow_control.queue_ttl"
                    :min="0"
                    :precision="0"
                    style="width: 100%;"
                  />
                </FormItem>
              </Col>
            </Row>
            <Row :gutter="24">
              <Col span="12">
                <FormItem
                  :label="$t('gatewayConfig.noEndpointQueueTtl')"
                  prop="epp_config.flow_control.no_endpoint_queue_ttl"
                >
                  <InputNumber
                    v-model="formData.epp_config.flow_control.no_endpoint_queue_ttl"
                    :min="0"
                    :precision="0"
                    style="width: 100%;"
                  />
                </FormItem>
              </Col>
              <Col span="12">
                <FormItem prop="epp_config.flow_control.enable_eviction">
                  <span slot="label" class="provider-label">
                    {{ $t('gatewayConfig.enableEviction') }}
                  </span>
                  <i-switch :disabled="true" :value="false" />
                  <span class="epp-off-hint">{{
                    $t('gatewayConfig.enableEvictionDisabledHint')
                  }}</span>
                </FormItem>
              </Col>
            </Row>
          </Card>

          <Card
            :title="$t('gatewayConfig.eppRuntime')"
            class="llm-section-card"
            style="margin-top:12px;"
          >
            <div class="llm-form-grid">
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.check.disabled">
                  <span slot="label" class="provider-label">
                    {{ $t('gatewayConfig.eppCheckDisabled') }}
                    <Tooltip placement="top" transfer max-width="320">
                      <div slot="content" class="provider-tip-content">
                        {{ $t('gatewayConfig.eppCheckDisabledTip') }}
                      </div>
                      <Icon
                        type="ios-help-circle-outline"
                        class="provider-help-icon"
                      />
                    </Tooltip>
                  </span>
                  <i-switch v-model="formData.epp_runtime.check.disabled" />
                </FormItem>
              </div>
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.check.check_interval">
                  <span slot="label">{{ $t('gatewayConfig.eppCheckInterval') }}</span>
                  <DurationInput
                    v-model="formData.epp_runtime.check.check_interval"
                    default-unit="s"
                  />
                </FormItem>
              </div>
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.check.fail_threshold">
                  <span slot="label">{{ $t('gatewayConfig.eppFailThreshold') }}</span>
                  <InputNumber
                    v-model="formData.epp_runtime.check.fail_threshold"
                    :min="1"
                    :precision="0"
                    style="width: 100%;"
                  />
                </FormItem>
              </div>
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.check.cooldown">
                  <span slot="label" class="provider-label">
                    {{ $t('gatewayConfig.eppCooldown') }}
                    <Tooltip placement="top" transfer max-width="320">
                      <div slot="content" class="provider-tip-content">
                        {{ $t('gatewayConfig.eppCooldownTip') }}
                      </div>
                      <Icon
                        type="ios-help-circle-outline"
                        class="provider-help-icon"
                      />
                    </Tooltip>
                  </span>
                  <DurationInput
                    v-model="formData.epp_runtime.check.cooldown"
                    default-unit="s"
                  />
                </FormItem>
              </div>
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.check.success_threshold">
                  <span slot="label">{{ $t('gatewayConfig.eppSuccessThreshold') }}</span>
                  <InputNumber
                    v-model="formData.epp_runtime.check.success_threshold"
                    :min="1"
                    :precision="0"
                    style="width: 100%;"
                  />
                </FormItem>
              </div>
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.timeout.connect">
                  <span slot="label">{{ $t('gatewayConfig.eppConnectTimeout') }}</span>
                  <DurationInput
                    v-model="formData.epp_runtime.timeout.connect"
                    default-unit="ms"
                  />
                </FormItem>
              </div>
              <div class="llm-form-grid-item">
                <FormItem prop="epp_runtime.timeout.call">
                  <span slot="label" class="provider-label">
                    {{ $t('gatewayConfig.eppCallTimeout') }}
                    <Tooltip placement="top" transfer max-width="320">
                      <div slot="content" class="provider-tip-content">
                        {{ $t('gatewayConfig.eppCallTimeoutTip') }}
                      </div>
                      <Icon
                        type="ios-help-circle-outline"
                        class="provider-help-icon"
                      />
                    </Tooltip>
                  </span>
                  <DurationInput
                    v-model="formData.epp_runtime.timeout.call"
                    default-unit="s"
                  />
                </FormItem>
              </div>
            </div>
          </Card>
        </template>
      </Card>
    </Form>
  </div>
</template>

<script>
import { cloneDeep } from 'lodash';
import DurationInput from '@/components/DurationInput';

const SELECT_ALL_MODELS_VALUE = '__SELECT_ALL_MODELS__';

function defaultKeyPolicy() {
    return {
        strategy: 'weighted_random',
        max_retries: 0,
        retry_backoff_initial: 500,
        retry_backoff_max: 5000
    };
}

function defaultKeyAffinity() {
    return {
        enabled: true,
        ttl: 600,
        redis_prefix: 'bfe:ai:key_affinity',
        penalty_enable: true,
        penalty_ttl_429: 60,
        penalty_ttl_auth: 300
    };
}

function defaultEppConfig() {
    return {
        load_profile: 'balanced',
        affinity: 'medium',
        prefix_cache_affinity: true,
        session_affinity_enabled: false,
        session_affinity_header: '',
        kv_cache_utilization_max: 0.9,
        waiting_queue_max: 0,
        running_requests_max: 0,
        fallback_on_empty: false,
        metrics_staleness_threshold_ms: 200,
        flow_control: {
            max_requests: -1,
            // EPP 默认排队预算 9s（与 epp_runtime 调用超时默认 11s 搭配，满足 call > max(TTL)）
            queue_ttl: 9,
            no_endpoint_queue_ttl: 9,
            enable_eviction: false
        }
    };
}

function defaultNormalizeUpstreamError() {
    return {
        enabled: false,
        stream_enabled: false,
        unrecognized_action: 'passthrough',
        max_body_bytes: 65536,
        redact_secrets: true
    };
}

function defaultEppRuntime() {
    return {
        check: {
            disabled: false,
            check_interval: '2s',
            fail_threshold: 3,
            cooldown: '45s',
            success_threshold: 2
        },
        timeout: {
            connect: '500ms',
            call: '11s'
        }
    };
}

// 解析 Go duration 字符串：合法且 > 0 时返回毫秒数，否则返回 NaN
// 语法与 time.ParseDuration 对齐：允许前导 '+'，允许 "1." / ".5" 形式的小数
function parseDurationMs(str) {
    if (typeof str !== 'string') {
        return NaN;
    }
    let source = str;
    if (source.charAt(0) === '+') {
        source = source.slice(1);
    }
    const re = /(\d+(?:\.\d*)?|\.\d+)(ns|us|µs|ms|s|m|h)/g;
    const unitMs = {
        ns: 1e-6,
        us: 1e-3,
        'µs': 1e-3,
        ms: 1,
        s: 1000,
        m: 60000,
        h: 3600000
    };
    let total = 0;
    let matched = false;
    let lastIndex = 0;
    let m;
    while ((m = re.exec(str)) !== null) {
        if (m.index !== lastIndex) {
            return NaN;
        }
        lastIndex = m.index + m[0].length;
        total += parseFloat(m[1]) * unitMs[m[2]];
        matched = true;
    }
    if (!matched || lastIndex !== str.length) {
        return NaN;
    }
    return total;
}

function toBoolean(value, defaultValue) {
    if (value === true || value === 'true' || value === 1 || value === '1') {
        return true;
    }
    if (value === false || value === 'false' || value === 0 || value === '0') {
        return false;
    }
    return defaultValue;
}

export default {
    name: 'GatewayConfig',

    components: {
        DurationInput
    },

    props: {
        reportFlag: {
            type: Boolean,
            default: false
        },
        llmConfigData: {
            type: Object,
            default() {
                return {};
            }
        },
        balanceModeData: {
            type: Object,
            default() {
                return {};
            }
        },
        isAdd: {
            type: Boolean,
            default: false
        },
        stepsCurrentState: {
            type: Number,
            default: 0
        }
    },

    data() {
        const that = this;
        const validateProvider = (rule, value, callback) => {
            if (!value) {
                callback(new Error(that.$t('gatewayConfig.ownedProviderRequired')));
                return;
            }
            callback();
        };
        const validateModels = (rule, value, callback) => {
            if (!value || !value.length) {
                callback(new Error(that.$t('gatewayConfig.modelsRequired')));
                return;
            }
            const allowed = that.providerModels;
            const invalid = value.find(item => allowed.indexOf(item) === -1);
            if (invalid) {
                callback(new Error(that.$t('gatewayConfig.modelNotInProvider', { model: invalid })));
                return;
            }
            callback();
        };
        const validateMatchPrefix = (rule, value, callback) => {
            if (!that.formData.strip_prefix) {
                callback();
                return;
            }
            if (!value || !String(value).trim()) {
                callback(new Error(that.$t('gatewayConfig.matchPrefixRequiredWhenStrip')));
                return;
            }
            if (!String(value).endsWith('/')) {
                callback(new Error(that.$t('gatewayConfig.matchPrefixMustEndWithSlash')));
                return;
            }
            callback();
        };
        const validatePriceMissAction = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            if (['fallback_chat', 'bill_zero', 'reject'].indexOf(value) === -1) {
                callback(new Error(that.$t('gatewayConfig.priceMissActionInvalid')));
                return;
            }
            callback();
        };
        // 每把上游 Key 的最大并发会话数：缺省/0 = 不限，其余须为 >=0 整数（api 校验规则逐条对齐）
        const validateMaxConcurrencyPerKey = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const num = Number(value);
            if (!Number.isInteger(num) || num < 0) {
                callback(new Error(that.$t('gatewayConfig.maxConcurrencyPerKeyInvalid')));
                return;
            }
            callback();
        };
        const validateEnsureReasoningContent = (rule, value, callback) => {
            const list = Array.isArray(value) ? value : [];
            const seen = {};
            for (let i = 0; i < list.length; i++) {
                const proto = list[i];
                if (!proto || !String(proto).trim()) {
                    callback(new Error(that.$t('gatewayConfig.ensureReasoningContentInvalid')));
                    return;
                }
                if (['openai', 'anthropic'].indexOf(proto) === -1) {
                    callback(new Error(that.$t('gatewayConfig.ensureReasoningContentInvalid')));
                    return;
                }
                if (seen[proto]) {
                    callback(new Error(that.$t('gatewayConfig.ensureReasoningContentInvalid')));
                    return;
                }
                seen[proto] = true;
                const provider = that.selectedProvider;
                const protocols =
                    provider &&
                    Array.isArray(provider.model_protocols) &&
                    provider.model_protocols.length
                        ? provider.model_protocols
                        : ['openai'];
                if (protocols.indexOf(proto) === -1) {
                    callback(
                        new Error(
                            that.$t('gatewayConfig.ensureReasoningContentNotInProvider', {
                                proto,
                                protocols: protocols.join(', ')
                            })
                        )
                    );
                    return;
                }
            }
            callback();
        };
        const validateMappings = (rule, value, callback) => {
            const mappings = value || [];
            const sources = {};
            for (let i = 0; i < mappings.length; i++) {
                const source = String(mappings[i].source_model || '').trim();
                const target = String(mappings[i].target_model || '').trim();
                if (!source && !target) {
                    continue;
                }
                if (!source) {
                    callback(new Error(that.$t('gatewayConfig.modelMappingKeyRequired', { line: i + 1 })));
                    return;
                }
                if (!target) {
                    callback(new Error(that.$t('gatewayConfig.modelMappingValueRequired', { line: i + 1 })));
                    return;
                }
                if (sources[source]) {
                    callback(new Error(that.$t('gatewayConfig.duplicateModelName')));
                    return;
                }
                sources[source] = true;
            }
            callback();
        };
        const validateKeys = (rule, value, callback) => {
            const keys = (value || []).filter(item => String(item.name || '').trim());
            if (!keys.length) {
                callback();
                return;
            }
            const names = {};
            const providerKeyNames = that.providerKeys.map(item => item.name);
            let sum = 0;
            for (let i = 0; i < keys.length; i++) {
                const name = String(keys[i].name || '').trim();
                const weight = Number(keys[i].weight);
                if (providerKeyNames.indexOf(name) === -1) {
                    callback(new Error(that.$t('gatewayConfig.keyNotInProvider', { name })));
                    return;
                }
                if (names[name]) {
                    callback(new Error(that.$t('gatewayConfig.keyNameDuplicate')));
                    return;
                }
                names[name] = true;
                if (!Number.isFinite(weight) || weight < 0 || weight > 100) {
                    callback(new Error(that.$t('gatewayConfig.keyWeightRangeError')));
                    return;
                }
                sum += weight;
            }
            if (sum !== 100) {
                callback(new Error(that.$t('gatewayConfig.keysWeightSumError')));
                return;
            }
            callback();
        };
        const validateKeyPolicyMaxRetries = (rule, value, callback) => {
            const retries = Number(value);
            if (!Number.isFinite(retries) || retries < 0 || !Number.isInteger(retries)) {
                callback(new Error(that.$t('gatewayConfig.keyPolicyMaxRetriesInvalid')));
                return;
            }
            callback();
        };
        const validateBackoffMax = (rule, value, callback) => {
            const initial = Number(that.formData.key_policy.retry_backoff_initial);
            const max = Number(value);
            if (Number.isFinite(initial) && Number.isFinite(max) && max < initial) {
                callback(new Error(that.$t('gatewayConfig.keyPolicyBackoffMaxInvalid')));
                return;
            }
            callback();
        };
        const validateKeyAffinityTtl = (rule, value, callback) => {
            if (!that.formData.key_affinity.enabled) {
                callback();
                return;
            }
            const ttl = Number(value);
            if (!Number.isFinite(ttl) || ttl <= 0 || !Number.isInteger(ttl)) {
                callback(new Error(that.$t('gatewayConfig.keyAffinityTtlInvalid')));
                return;
            }
            callback();
        };
        const validateKeyAffinityPenaltyTtl = invalidKey => (rule, value, callback) => {
            if (!that.formData.key_affinity.enabled || !that.formData.key_affinity.penalty_enable) {
                callback();
                return;
            }
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            const range = invalidKey === 'gatewayConfig.keyAffinityPenaltyTtl429Invalid'
                ? { min: 10, max: 600 }
                : { min: 60, max: 1800 };
            if (!Number.isInteger(n) || n < range.min || n > range.max) {
                callback(new Error(that.$t(invalidKey)));
                return;
            }
            callback();
        };
        const validateKeyAffinityRedisPrefix = (rule, value, callback) => {
            if (!that.formData.key_affinity.enabled) {
                callback();
                return;
            }
            if (!value || !String(value).trim()) {
                callback(new Error(that.$t('gatewayConfig.keyAffinityRedisPrefixRequired')));
                return;
            }
            callback();
        };
        const validateSessionAffinityHeader = (rule, value, callback) => {
            if (
                !that.formData.epp_config.session_affinity_enabled ||
                that.formData.epp_config.affinity === 'off'
            ) {
                callback();
                return;
            }
            if (!value || !String(value).trim()) {
                callback(new Error(that.$t('gatewayConfig.sessionAffinityHeaderRequired')));
                return;
            }
            callback();
        };

        const validateKvCacheUtilizationMax = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isFinite(n) || n <= 0 || n > 1) {
                callback(new Error(that.$t('gatewayConfig.kvCacheUtilizationMaxInvalid')));
                return;
            }
            callback();
        };

        const validateQueueTtl = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                revalidateEppCallTimeout();
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isFinite(n) || !Number.isInteger(n) || n < 0) {
                callback(new Error(that.$t('gatewayConfig.queueTtlInvalid')));
                return;
            }
            revalidateEppCallTimeout();
            callback();
        };

        const validateMaxRequests = (rule, value, callback) => {
            if (that.maxRequestsMode === 'unlimited') {
                callback();
                return;
            }
            if (value == null || value === '') {
                callback(new Error(that.$t('gatewayConfig.maxRequestsRequired')));
                return;
            }
            const n = Number(value);
            if (!Number.isInteger(n) || n <= 0) {
                callback(new Error(that.$t('gatewayConfig.maxRequestsRequired')));
                return;
            }
            callback();
        };

        const validateNoEndpointQueueTtl = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                revalidateEppCallTimeout();
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isFinite(n) || !Number.isInteger(n) || n < 0) {
                callback(new Error(that.$t('gatewayConfig.noEndpointQueueTtlInvalid')));
                return;
            }
            revalidateEppCallTimeout();
            callback();
        };

        const validateWaitingQueueMax = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isFinite(n) || n < 0) {
                callback(new Error(that.$t('gatewayConfig.waitingQueueMaxInvalid')));
                return;
            }
            callback();
        };

        const validateRunningRequestsMax = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isFinite(n) || n < 0) {
                callback(new Error(that.$t('gatewayConfig.runningRequestsMaxInvalid')));
                return;
            }
            callback();
        };

        const validateMetricsStalenessThresholdMs = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isInteger(n) || n <= 0) {
                callback(new Error(that.$t('gatewayConfig.metricsStalenessThresholdMsInvalid')));
                return;
            }
            callback();
        };

        const validateEnableEviction = (rule, value, callback) => {
            if (value === true || value === 'true' || value === 1 || value === '1') {
                callback(new Error(that.$t('gatewayConfig.enableEvictionInvalid')));
                return;
            }
            callback();
        };

        const validateNormalizeUnrecognizedAction = (rule, value, callback) => {
            if (value == null || value === '') {
                callback();
                return;
            }
            if (['passthrough', 'rewrite_generic'].indexOf(value) === -1) {
                callback(new Error(that.$t('gatewayConfig.normalizeUnrecognizedActionInvalid')));
                return;
            }
            callback();
        };

        const validateNormalizeMaxBodyBytes = (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isInteger(n) || n < 0 || n > 4194304) {
                callback(new Error(that.$t('gatewayConfig.normalizeMaxBodyBytesInvalid')));
                return;
            }
            callback();
        };

        const validateEppRuntimeDuration = invalidKey => (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            if (!(parseDurationMs(value) > 0)) {
                callback(new Error(that.$t(invalidKey)));
                return;
            }
            callback();
        };

        const validateEppCallTimeoutVsQueueTtl = (rule, value, callback) => {
            if (that.formData.balance_mode !== 'EPP') {
                callback();
                return;
            }
            const fc = (that.formData.epp_config && that.formData.epp_config.flow_control) || {};
            const rawQ = fc.queue_ttl;
            const rawNe = fc.no_endpoint_queue_ttl;
            const q = rawQ === undefined || rawQ === null || rawQ === '' ? 60 : Number(rawQ);
            const ne = rawNe === undefined || rawNe === null || rawNe === '' ? q : Number(rawNe);
            if (!Number.isInteger(q) || !Number.isInteger(ne)) {
                callback();
                return;
            }
            const ttlMax = Math.max(q, ne);
            if (ttlMax <= 0) {
                // 0 = 显式禁用驱逐，排队预算不再约束调用超时
                callback();
                return;
            }
            const callStr =
                value === undefined || value === null || value === ''
                    ? defaultEppRuntime().timeout.call
                    : String(value);
            if (!(parseDurationMs(callStr) > ttlMax * 1000)) {
                callback(
                    new Error(
                        that.$t('gatewayConfig.eppCallTimeoutVsQueueTtlInvalid', { max: ttlMax })
                    )
                );
                return;
            }
            callback();
        };

        const revalidateEppCallTimeout = () => {
            if (that.$refs.formData) {
                that.$refs.formData.validateField('epp_runtime.timeout.call');
            }
        };

        const validateEppRuntimeThreshold = invalidKey => (rule, value, callback) => {
            if (value === undefined || value === null || value === '') {
                callback();
                return;
            }
            const n = Number(value);
            if (!Number.isInteger(n) || n < 1) {
                callback(new Error(that.$t(invalidKey)));
                return;
            }
            callback();
        };

        return {
            selectAllModelsMarker: SELECT_ALL_MODELS_VALUE,
            providerNames: [],
            providerNamesLoading: false,
            providerDetailLoading: false,
            selectedProvider: null,
            maxRequestsModeValue: 'unlimited',
            maxRequestsLimitedValue: null,
            formData: {
                provider: '',
                match_prefix: '',
                strip_prefix: false,
                price_miss_action: 'fallback_chat',
                ensure_reasoning_content: [],
                // api-define：缺省 0 = 不限；表单内以 0 表示不限
                max_concurrency_per_key: 0,
                models: [],
                model_mappings: [{ source_model: '', target_model: '' }],
                keys: [{ name: '', weight: 0 }],
                key_policy: defaultKeyPolicy(),
                key_affinity: defaultKeyAffinity(),
                normalize_upstream_error: defaultNormalizeUpstreamError(),
                balance_mode: 'WRR',
                epp_config: defaultEppConfig(),
                epp_runtime: defaultEppRuntime()
            },
            ruleValidate: {
                provider: [{ validator: validateProvider, trigger: 'change', required: true }],
                models: [{ validator: validateModels, trigger: 'change', required: true }],
                match_prefix: [{ validator: validateMatchPrefix, trigger: 'blur' }],
                price_miss_action: [{ validator: validatePriceMissAction, trigger: 'change' }],
                ensure_reasoning_content: [
                    { validator: validateEnsureReasoningContent, trigger: 'change' }
                ],
                max_concurrency_per_key: [
                    { validator: validateMaxConcurrencyPerKey, trigger: 'change' }
                ],
                model_mappings: [{ validator: validateMappings, trigger: 'change' }],
                keys: [{ validator: validateKeys, trigger: 'change' }],
                'key_policy.max_retries': [{ validator: validateKeyPolicyMaxRetries, trigger: 'change' }],
                'key_policy.retry_backoff_max': [{ validator: validateBackoffMax, trigger: 'change' }],
                'key_affinity.ttl': [{ validator: validateKeyAffinityTtl, trigger: 'change' }],
                'key_affinity.redis_prefix': [{ validator: validateKeyAffinityRedisPrefix, trigger: 'blur' }],
                'key_affinity.penalty_ttl_429': [
                    { validator: validateKeyAffinityPenaltyTtl('gatewayConfig.keyAffinityPenaltyTtl429Invalid'), trigger: 'change' }
                ],
                'key_affinity.penalty_ttl_auth': [
                    { validator: validateKeyAffinityPenaltyTtl('gatewayConfig.keyAffinityPenaltyTtlAuthInvalid'), trigger: 'change' }
                ],
                'epp_config.session_affinity_header': [{ validator: validateSessionAffinityHeader, trigger: 'blur' }],
                'epp_config.kv_cache_utilization_max': [
                    { validator: validateKvCacheUtilizationMax, trigger: 'change' }
                ],
                'epp_config.waiting_queue_max': [
                    { validator: validateWaitingQueueMax, trigger: 'change' }
                ],
                'epp_config.running_requests_max': [
                    { validator: validateRunningRequestsMax, trigger: 'change' }
                ],
                'epp_config.metrics_staleness_threshold_ms': [
                    { validator: validateMetricsStalenessThresholdMs, trigger: 'change' }
                ],
                'epp_config.flow_control.max_requests': [
                    { validator: validateMaxRequests, trigger: 'change' }
                ],
                'epp_config.flow_control.queue_ttl': [
                    { validator: validateQueueTtl, trigger: 'change' }
                ],
                'epp_config.flow_control.no_endpoint_queue_ttl': [
                    { validator: validateNoEndpointQueueTtl, trigger: 'change' }
                ],
                'epp_config.flow_control.enable_eviction': [
                    { validator: validateEnableEviction, trigger: 'change' }
                ],
                'normalize_upstream_error.unrecognized_action': [
                    { validator: validateNormalizeUnrecognizedAction, trigger: 'change' }
                ],
                'normalize_upstream_error.max_body_bytes': [
                    { validator: validateNormalizeMaxBodyBytes, trigger: 'change' }
                ],
                'epp_runtime.check.check_interval': [
                    {
                        validator: validateEppRuntimeDuration('gatewayConfig.eppCheckIntervalInvalid'),
                        trigger: 'blur'
                    }
                ],
                'epp_runtime.check.cooldown': [
                    {
                        validator: validateEppRuntimeDuration('gatewayConfig.eppCooldownInvalid'),
                        trigger: 'blur'
                    }
                ],
                'epp_runtime.check.fail_threshold': [
                    {
                        validator: validateEppRuntimeThreshold('gatewayConfig.eppFailThresholdInvalid'),
                        trigger: 'change'
                    }
                ],
                'epp_runtime.check.success_threshold': [
                    {
                        validator: validateEppRuntimeThreshold('gatewayConfig.eppSuccessThresholdInvalid'),
                        trigger: 'change'
                    }
                ],
                'epp_runtime.timeout.connect': [
                    {
                        validator: validateEppRuntimeDuration('gatewayConfig.eppConnectTimeoutInvalid'),
                        trigger: 'blur'
                    }
                ],
                'epp_runtime.timeout.call': [
                    {
                        validator: validateEppRuntimeDuration('gatewayConfig.eppCallTimeoutInvalid'),
                        trigger: 'blur'
                    },
                    {
                        validator: validateEppCallTimeoutVsQueueTtl,
                        trigger: 'change'
                    }
                ]
            }
        };
    },

    computed: {
        providerModels() {
            return (this.selectedProvider && this.selectedProvider.models) || [];
        },
        // 会话亲和 Header 展示条件：亲和强度非 off 且会话亲和开启（kv_cache 同行动态列宽依赖）
        showSessionAffinityHeader() {
            return (
                this.formData.epp_config.affinity !== 'off' &&
                this.formData.epp_config.session_affinity_enabled
            );
        },
        providerKeys() {
            return (this.selectedProvider && this.selectedProvider.keys) || [];
        },
        allModelsSelected() {
            const all = this.providerModels;
            if (!all.length) {
                return false;
            }
            const selected = this.formData.models || [];
            return all.every(model => selected.includes(model));
        },
        maxRequestsMode: {
                get() {
                    return this.maxRequestsModeValue;
                },
                set(val) {
                    this.maxRequestsModeValue = val;
                    if (this.formData.epp_config && this.formData.epp_config.flow_control) {
                        if (val === 'unlimited') {
                            this.maxRequestsLimitedValue = this.formData.epp_config.flow_control.max_requests;
                            this.formData.epp_config.flow_control.max_requests = -1;
                        } else {
                            const restored = this.maxRequestsLimitedValue != null && this.maxRequestsLimitedValue !== -1
                                ? this.maxRequestsLimitedValue
                                : null;
                            this.formData.epp_config.flow_control.max_requests = restored;
                        }
                    }
                }
            }
    },

    watch: {
        reportFlag() {
            this.handleSubmit();
        },
        llmConfigData: {
            handler(val) {
                this.applyLlmConfig(val);
            },
            immediate: true,
            deep: true
        },
        balanceModeData: {
            handler(val) {
                this.applyBalanceModeData(val);
            },
            immediate: true,
            deep: true
        },
        'formData.strip_prefix'(val) {
            if (!val) {
                this.formData.match_prefix = '';
            }
        }
    },

    mounted() {
        this.fetchProviderNames();
    },

    methods: {
        onForwardModelsChange(value) {
            const selected = value || [];
            const marker = this.selectAllModelsMarker;
            if (!selected.includes(marker)) {
                this.formData.models = selected;
                return;
            }
            this.formData.models = this.providerModels.slice();
        },
        fetchProviderNames() {
            this.providerNamesLoading = true;
            this.$request({
                url: 'providers/actions/get-provider-names',
                method: 'get',
                openapi: true
            })
                .then(res => {
                    if (res.status === 200) {
                        this.providerNames = (res.data.Data && res.data.Data.names) || [];
                        if (this.formData.provider) {
                            this.loadProviderDetail(this.formData.provider);
                        }
                    }
                })
                .finally(() => {
                    this.providerNamesLoading = false;
                });
        },
        loadProviderDetail(name) {
            if (!name) {
                this.selectedProvider = null;
                return Promise.resolve();
            }
            this.providerDetailLoading = true;
            return this.$request({
                url: this.$urlFormat('providers/{provider_name}', {
                    provider_name: name
                }),
                method: 'get',
                openapi: true
            })
                .then(res => {
                    if (this.formData.provider !== name) {
                        return;
                    }
                    if (res.status === 200 && res.data.Data) {
                        this.selectedProvider = res.data.Data;
                        this.syncFormWithProvider();
                    } else {
                        this.selectedProvider = null;
                    }
                })
                .catch(() => {
                    if (this.formData.provider === name) {
                        this.selectedProvider = null;
                    }
                })
                .finally(() => {
                    if (this.formData.provider === name) {
                        this.providerDetailLoading = false;
                    }
                });
        },
        applyLlmConfig(val) {
            const src = val || {};
            this.formData.provider = src.provider || '';
            this.formData.match_prefix = src.match_prefix || '';
            this.formData.strip_prefix = !!src.strip_prefix;
            this.formData.price_miss_action = src.price_miss_action || 'fallback_chat';
            this.formData.ensure_reasoning_content = Array.isArray(src.ensure_reasoning_content)
                ? src.ensure_reasoning_content.slice()
                : [];
            this.formData.max_concurrency_per_key =
                src.max_concurrency_per_key != null
                    ? Number(src.max_concurrency_per_key)
                    : 0;
            this.formData.models = (src.models || []).slice();
            this.formData.model_mappings =
                src.model_mappings && src.model_mappings.length
                    ? cloneDeep(src.model_mappings)
                    : [{ source_model: '', target_model: '' }];
            this.formData.keys =
                src.keys && src.keys.length
                    ? src.keys.map(item => ({
                        name: item.name || '',
                        weight: item.weight != null ? Number(item.weight) : 0
                    }))
                    : [{ name: '', weight: 0 }];
            this.formData.key_policy = {
                ...defaultKeyPolicy(),
                ...(src.key_policy || {})
            };
            const affinitySrc = src.key_affinity || {};
            this.formData.key_affinity = {
                enabled: toBoolean(affinitySrc.enabled, true),
                ttl: affinitySrc.ttl != null ? Number(affinitySrc.ttl) : 600,
                redis_prefix: affinitySrc.redis_prefix || 'bfe:ai:key_affinity',
                penalty_enable: toBoolean(affinitySrc.penalty_enable, true),
                penalty_ttl_429: affinitySrc.penalty_ttl_429 != null ? Number(affinitySrc.penalty_ttl_429) : 60,
                penalty_ttl_auth: affinitySrc.penalty_ttl_auth != null ? Number(affinitySrc.penalty_ttl_auth) : 300
            };
            const nueSrc = src.normalize_upstream_error || {};
            const nueDefault = defaultNormalizeUpstreamError();
            this.formData.normalize_upstream_error = {
                enabled: toBoolean(nueSrc.enabled, nueDefault.enabled),
                stream_enabled: toBoolean(nueSrc.stream_enabled, nueDefault.stream_enabled),
                unrecognized_action: nueSrc.unrecognized_action || nueDefault.unrecognized_action,
                max_body_bytes: nueSrc.max_body_bytes != null
                    ? Number(nueSrc.max_body_bytes)
                    : nueDefault.max_body_bytes,
                redact_secrets: toBoolean(nueSrc.redact_secrets, nueDefault.redact_secrets)
            };
            if (this.formData.provider) {
                this.loadProviderDetail(this.formData.provider);
            } else {
                this.selectedProvider = null;
            }
        },
        applyBalanceModeData(val) {
            const src = val || {};
            this.$set(this.formData, 'balance_mode', src.balance_mode || 'WRR');
            this.sourceHasEppConfig = !!src.epp_config;
            this.sourceHasEppRuntime = !!src.epp_runtime;
            const eppSrc = src.epp_config || {};
            const maxRequests = (eppSrc.flow_control || {}).max_requests != null
                ? Number((eppSrc.flow_control || {}).max_requests)
                : -1;
            this.maxRequestsModeValue = maxRequests === -1 ? 'unlimited' : 'limited';
            this.maxRequestsLimitedValue = maxRequests === -1 ? null : maxRequests;
            this.formData.epp_config = {
                ...defaultEppConfig(),
                ...eppSrc,
                load_profile: eppSrc.load_profile || 'balanced',
                affinity: eppSrc.affinity || 'medium',
                prefix_cache_affinity: toBoolean(eppSrc.prefix_cache_affinity, true),
                session_affinity_enabled: toBoolean(eppSrc.session_affinity_enabled, false),
                session_affinity_header: eppSrc.session_affinity_header || '',
                kv_cache_utilization_max: eppSrc.kv_cache_utilization_max != null ? Number(eppSrc.kv_cache_utilization_max) : 0.9,
                waiting_queue_max: eppSrc.waiting_queue_max != null ? Number(eppSrc.waiting_queue_max) : 0,
                running_requests_max: eppSrc.running_requests_max != null ? Number(eppSrc.running_requests_max) : 0,
                fallback_on_empty: toBoolean(eppSrc.fallback_on_empty, false),
                metrics_staleness_threshold_ms: eppSrc.metrics_staleness_threshold_ms != null ? Number(eppSrc.metrics_staleness_threshold_ms) : 200,
                flow_control: {
                    ...defaultEppConfig().flow_control,
                    ...(eppSrc.flow_control || {}),
                    max_requests: maxRequests,
                    queue_ttl: (eppSrc.flow_control || {}).queue_ttl != null
                        ? Number((eppSrc.flow_control || {}).queue_ttl)
                        : defaultEppConfig().flow_control.queue_ttl,
                    no_endpoint_queue_ttl: (eppSrc.flow_control || {}).no_endpoint_queue_ttl != null
                        ? Number((eppSrc.flow_control || {}).no_endpoint_queue_ttl)
                        : defaultEppConfig().flow_control.no_endpoint_queue_ttl,
                    enable_eviction: false
                }
            };
            // epp_runtime 回读：GET 返回 null 时按默认展示（不误判为已落盘）
            const rtSrc = src.epp_runtime || {};
            const rtCheck = rtSrc.check || {};
            const rtTimeout = rtSrc.timeout || {};
            const rtDefault = defaultEppRuntime();
            this.$set(this.formData, 'epp_runtime', {
                check: {
                    disabled: toBoolean(rtCheck.disabled, rtDefault.check.disabled),
                    check_interval: rtCheck.check_interval != null
                        ? rtCheck.check_interval
                        : rtDefault.check.check_interval,
                    fail_threshold: rtCheck.fail_threshold != null
                        ? Number(rtCheck.fail_threshold)
                        : rtDefault.check.fail_threshold,
                    cooldown: rtCheck.cooldown != null
                        ? rtCheck.cooldown
                        : rtDefault.check.cooldown,
                    success_threshold: rtCheck.success_threshold != null
                        ? Number(rtCheck.success_threshold)
                        : rtDefault.check.success_threshold
                },
                timeout: {
                    connect: rtTimeout.connect != null
                        ? rtTimeout.connect
                        : rtDefault.timeout.connect,
                    call: rtTimeout.call != null
                        ? rtTimeout.call
                        : rtDefault.timeout.call
                }
            });
        },
        syncFormWithProvider() {
            const allowedModels = this.providerModels;
            this.formData.models = (this.formData.models || []).filter(
                item => allowedModels.indexOf(item) !== -1
            );
            const allowedKeys = this.providerKeys.map(item => item.name);
            this.formData.keys = (this.formData.keys || []).map(item => ({
                ...item,
                name: allowedKeys.indexOf(item.name) !== -1 ? item.name : ''
            }));
            if (!this.formData.keys.length) {
                this.formData.keys = [{ name: '', weight: 0 }];
            }
            this.validateKeysState();
        },
        onProviderChange(name) {
            if (!name) {
                this.selectedProvider = null;
                this.formData.models = [];
                this.formData.keys = [{ name: '', weight: 0 }];
                this.validateKeysState();
                return;
            }
            this.loadProviderDetail(name);
        },
        changeMappingTarget(index, value) {
            const mapping = this.formData.model_mappings[index];
            if (!mapping) {
                return;
            }
            mapping.target_model = value;
            // 左侧为空时自动带出同名，已填写则不覆盖，保持可改
            if (!String(mapping.source_model || '').trim() && value) {
                mapping.source_model = value;
            }
            this.$nextTick(() => {
                if (this.$refs.formData) {
                    this.$refs.formData.validateField('model_mappings');
                }
            });
        },
        addModelRedirect() {
            this.formData.model_mappings.push({ source_model: '', target_model: '' });
        },
        removeModelMapping(index) {
            this.formData.model_mappings.splice(index, 1);
            if (!this.formData.model_mappings.length) {
                this.formData.model_mappings.push({ source_model: '', target_model: '' });
            }
        },
        addKey() {
            this.formData.keys.push({ name: '', weight: 0 });
            this.$nextTick(() => {
                this.validateKeysState();
            });
        },
        availableProviderKeys(index) {
            const current = String(
                (this.formData.keys[index] && this.formData.keys[index].name) || ''
            ).trim();
            const taken = {};
            (this.formData.keys || []).forEach((item, i) => {
                if (i === index) {
                    return;
                }
                const name = String((item && item.name) || '').trim();
                if (name) {
                    taken[name] = true;
                }
            });
            return (this.providerKeys || []).filter(item => {
                const name = item && item.name;
                if (!name) {
                    return false;
                }
                return name === current || !taken[name];
            });
        },
        removeKey(index) {
            this.formData.keys.splice(index, 1);
            if (!this.formData.keys.length) {
                this.formData.keys.push({ name: '', weight: 0 });
            }
            this.validateKeysState();
        },
        keyNameRules(index) {
            const item = this.formData.keys[index] || {};
            if (!String(item.name || '').trim()) {
                return [];
            }
            return [
                {
                    required: true,
                    message: this.$t('gatewayConfig.keyNameRequired'),
                    trigger: 'change'
                }
            ];
        },
        keyWeightRules(index) {
            const item = this.formData.keys[index] || {};
            if (!String(item.name || '').trim()) {
                return [];
            }
            return [
                {
                    type: 'number',
                    min: 0,
                    max: 100,
                    message: this.$t('gatewayConfig.keyWeightRangeError'),
                    trigger: 'change'
                }
            ];
        },
        validateKeysState() {
            if (this.$refs.formData) {
                this.$refs.formData.validateField('keys');
            }
        },
        buildEppConfig(epp) {
            const src = epp || {};
            const fc = src.flow_control || {};
            const maxRequests =
                fc.max_requests == null || fc.max_requests === '' || fc.max_requests === -1
                    ? -1
                    : Number(fc.max_requests);
            const sessionAffinityEnabled = !!src.session_affinity_enabled;
            return {
                load_profile: src.load_profile || 'balanced',
                affinity: src.affinity || 'medium',
                prefix_cache_affinity: !!src.prefix_cache_affinity,
                session_affinity_enabled: sessionAffinityEnabled,
                // 会话亲和性关闭时不下发 header（后端对存在的 key 一律校验合法性，空串会 422）
                ...(sessionAffinityEnabled
                    ? { session_affinity_header: src.session_affinity_header || '' }
                    : {}),
                kv_cache_utilization_max:
                    src.kv_cache_utilization_max != null ? Number(src.kv_cache_utilization_max) : 0.9,
                waiting_queue_max: src.waiting_queue_max != null ? Number(src.waiting_queue_max) : 0,
                running_requests_max:
                    src.running_requests_max != null ? Number(src.running_requests_max) : 0,
                fallback_on_empty: !!src.fallback_on_empty,
                metrics_staleness_threshold_ms:
                    src.metrics_staleness_threshold_ms != null
                        ? Number(src.metrics_staleness_threshold_ms)
                        : 200,
                flow_control: {
                    max_requests: maxRequests,
                    queue_ttl:
                        fc.queue_ttl != null && fc.queue_ttl !== ''
                            ? Number(fc.queue_ttl)
                            : defaultEppConfig().flow_control.queue_ttl,
                    no_endpoint_queue_ttl:
                        fc.no_endpoint_queue_ttl != null && fc.no_endpoint_queue_ttl !== ''
                            ? Number(fc.no_endpoint_queue_ttl)
                            : defaultEppConfig().flow_control.no_endpoint_queue_ttl,
                    enable_eviction: false
                }
            };
        },
        validateEppConfig(epp) {
            if (!epp) {
                return null;
            }
            if (
                epp.load_profile != null &&
                ['queue-first', 'balanced', 'kv-first'].indexOf(epp.load_profile) === -1
            ) {
                return this.$t('gatewayConfig.loadProfileInvalid');
            }
            if (
                epp.affinity != null &&
                ['off', 'low', 'medium', 'high'].indexOf(epp.affinity) === -1
            ) {
                return this.$t('gatewayConfig.affinityInvalid');
            }
            if (
                epp.session_affinity_enabled &&
                !String(epp.session_affinity_header || '').trim()
            ) {
                // 亲和强度 off 时该字段被隐藏、无法就地补填，给出可操作提示（后端契约仍要求 Header 非空）
                return epp.affinity === 'off'
                    ? this.$t('gatewayConfig.sessionAffinityHeaderRequiredWhenOff')
                    : this.$t('gatewayConfig.sessionAffinityHeaderRequired');
            }
            if (epp.kv_cache_utilization_max != null) {
                const kv = Number(epp.kv_cache_utilization_max);
                if (!Number.isFinite(kv) || kv <= 0 || kv > 1) {
                    return this.$t('gatewayConfig.kvCacheUtilizationMaxInvalid');
                }
            }
            if (epp.waiting_queue_max != null) {
                const waiting = Number(epp.waiting_queue_max);
                if (!Number.isFinite(waiting) || waiting < 0) {
                    return this.$t('gatewayConfig.waitingQueueMaxInvalid');
                }
            }
            if (epp.running_requests_max != null) {
                const running = Number(epp.running_requests_max);
                if (!Number.isFinite(running) || running < 0) {
                    return this.$t('gatewayConfig.runningRequestsMaxInvalid');
                }
            }
            if (epp.metrics_staleness_threshold_ms != null) {
                const staleness = Number(epp.metrics_staleness_threshold_ms);
                if (!Number.isInteger(staleness) || staleness <= 0) {
                    return this.$t('gatewayConfig.metricsStalenessThresholdMsInvalid');
                }
            }
            const fc = epp.flow_control || {};
            if (
                fc.max_requests != null &&
                fc.max_requests !== '' &&
                !(Number(fc.max_requests) === -1 || Number(fc.max_requests) > 0)
            ) {
                return this.$t('gatewayConfig.flowMaxRequestsInvalid');
            }
            if (
                fc.queue_ttl != null &&
                fc.queue_ttl !== '' &&
                (!Number.isInteger(Number(fc.queue_ttl)) || Number(fc.queue_ttl) < 0)
            ) {
                return this.$t('gatewayConfig.queueTtlInvalid');
            }
            if (
                fc.no_endpoint_queue_ttl != null &&
                fc.no_endpoint_queue_ttl !== '' &&
                (!Number.isInteger(Number(fc.no_endpoint_queue_ttl)) ||
                    Number(fc.no_endpoint_queue_ttl) < 0)
            ) {
                return this.$t('gatewayConfig.noEndpointQueueTtlInvalid');
            }
            if (fc.enable_eviction) {
                return this.$t('gatewayConfig.enableEvictionInvalid');
            }
            return null;
        },
        buildEppRuntime(rt) {
            const src = rt || {};
            const check = src.check || {};
            const timeout = src.timeout || {};
            const dft = defaultEppRuntime();
            return {
                check: {
                    disabled: toBoolean(check.disabled, dft.check.disabled),
                    check_interval:
                        check.check_interval != null && check.check_interval !== ''
                            ? String(check.check_interval)
                            : dft.check.check_interval,
                    fail_threshold:
                        check.fail_threshold != null && check.fail_threshold !== ''
                            ? Number(check.fail_threshold)
                            : dft.check.fail_threshold,
                    cooldown:
                        check.cooldown != null && check.cooldown !== ''
                            ? String(check.cooldown)
                            : dft.check.cooldown,
                    success_threshold:
                        check.success_threshold != null && check.success_threshold !== ''
                            ? Number(check.success_threshold)
                            : dft.check.success_threshold
                },
                timeout: {
                    connect:
                        timeout.connect != null && timeout.connect !== ''
                            ? String(timeout.connect)
                            : dft.timeout.connect,
                    call:
                        timeout.call != null && timeout.call !== ''
                            ? String(timeout.call)
                            : dft.timeout.call
                }
            };
        },
        validateEppRuntime(rt) {
            if (!rt) {
                return null;
            }
            const check = rt.check || {};
            const timeout = rt.timeout || {};
            const badDuration = value =>
                value != null && value !== '' && !(parseDurationMs(value) > 0);
            const badThreshold = value =>
                value != null &&
                value !== '' &&
                (!Number.isInteger(Number(value)) || Number(value) < 1);
            if (badDuration(check.check_interval)) {
                return this.$t('gatewayConfig.eppCheckIntervalInvalid');
            }
            if (badDuration(check.cooldown)) {
                return this.$t('gatewayConfig.eppCooldownInvalid');
            }
            if (badThreshold(check.fail_threshold)) {
                return this.$t('gatewayConfig.eppFailThresholdInvalid');
            }
            if (badThreshold(check.success_threshold)) {
                return this.$t('gatewayConfig.eppSuccessThresholdInvalid');
            }
            if (badDuration(timeout.connect)) {
                return this.$t('gatewayConfig.eppConnectTimeoutInvalid');
            }
            if (badDuration(timeout.call)) {
                return this.$t('gatewayConfig.eppCallTimeoutInvalid');
            }
            return null;
        },
        onBalanceModeChange(value) {
            if (value !== 'EPP') {
                return;
            }
            // 切到 EPP 且运行时参数未初始化时补一组默认值
            const rt = this.formData.epp_runtime;
            if (!rt || !rt.check || !rt.timeout) {
                this.$set(this.formData, 'epp_runtime', defaultEppRuntime());
            }
        },
        handleSubmit() {
            this.validateKeysState();
            this.$refs.formData.validate(valid => {
                if (!valid) {
                    this.$Message.error(this.$t('com.tipValidateError'));
                    return;
                }
                const tmpData = cloneDeep(this.formData);
                tmpData.model_mappings = (tmpData.model_mappings || []).filter(
                    item => item.source_model || item.target_model
                );
                tmpData.keys = (tmpData.keys || [])
                    .map(item => ({
                        name: String(item.name || '').trim(),
                        weight: Number(item.weight) || 0
                    }))
                    .filter(item => item.name);
                if (!tmpData.strip_prefix) {
                    delete tmpData.match_prefix;
                    delete tmpData.strip_prefix;
                }
                // 缺价处置动作：新建显式落值（api 约定省略等价默认，控制台不显式省略）
                tmpData.price_miss_action = tmpData.price_miss_action || 'fallback_chat';
                tmpData.ensure_reasoning_content = Array.isArray(tmpData.ensure_reasoning_content)
                    ? tmpData.ensure_reasoning_content
                    : [];
                // 单 Key 最大并发会话数：0（缺省）= 不限，与 api「省略等价默认」一致，不下发
                const maxConcurrencyPerKey = Number(tmpData.max_concurrency_per_key);
                if (Number.isInteger(maxConcurrencyPerKey) && maxConcurrencyPerKey > 0) {
                    tmpData.max_concurrency_per_key = maxConcurrencyPerKey;
                } else {
                    delete tmpData.max_concurrency_per_key;
                }
                const affinity = tmpData.key_affinity || {};
                tmpData.key_affinity = {
                    enabled: !!affinity.enabled,
                    ttl: Number(affinity.ttl) || 600,
                    redis_prefix: String(affinity.redis_prefix || 'bfe:ai:key_affinity'),
                    penalty_enable: toBoolean(affinity.penalty_enable, true),
                    penalty_ttl_429:
                        affinity.penalty_ttl_429 != null && affinity.penalty_ttl_429 !== ''
                            ? Number(affinity.penalty_ttl_429)
                            : 60,
                    penalty_ttl_auth:
                        affinity.penalty_ttl_auth != null && affinity.penalty_ttl_auth !== ''
                            ? Number(affinity.penalty_ttl_auth)
                            : 300
                };
                const nue = tmpData.normalize_upstream_error || {};
                tmpData.normalize_upstream_error = {
                    enabled: toBoolean(nue.enabled, false),
                    stream_enabled: toBoolean(nue.stream_enabled, false),
                    unrecognized_action: nue.unrecognized_action || 'passthrough',
                    max_body_bytes:
                        nue.max_body_bytes != null && nue.max_body_bytes !== ''
                            ? Number(nue.max_body_bytes)
                            : 65536,
                    redact_secrets: toBoolean(nue.redact_secrets, true)
                };
                tmpData.balance_mode = tmpData.balance_mode || 'WRR';
                // epp_config 非空即校验（含 WRR 时休眠保留的配置）；纯 WRR 新集群不提交 epp_config
                const hasEppConfig = tmpData.balance_mode === 'EPP' || this.sourceHasEppConfig;
                if (hasEppConfig) {
                    const eppError = this.validateEppConfig(tmpData.epp_config);
                    if (eppError) {
                        this.$Message.error(eppError);
                        return;
                    }
                    tmpData.epp_config = this.buildEppConfig(tmpData.epp_config);
                } else {
                    delete tmpData.epp_config;
                }
                // epp_runtime 非空即校验；纯 WRR 且原未配置时不提交（整体替换语义）
                const hasEppRuntime =
                    tmpData.balance_mode === 'EPP' || this.sourceHasEppRuntime;
                if (hasEppRuntime) {
                    const rtError = this.validateEppRuntime(tmpData.epp_runtime);
                    if (rtError) {
                        this.$Message.error(rtError);
                        return;
                    }
                    tmpData.epp_runtime = this.buildEppRuntime(tmpData.epp_runtime);
                } else {
                    delete tmpData.epp_runtime;
                }
                this.$emit('submitData', {
                    topic: 'llmConfigData',
                    data: tmpData
                });
            });
        }
    }
};
</script>

<style lang="less" scoped>
table {
    width: 100%;
    margin-top: 15px;
    font-size: 14px;
    @border-style: 1px solid #e7e9f0;
    border-top: @border-style;
    border-left: @border-style;
    border-collapse: collapse;

    td,
    th {
        border-bottom: @border-style;
        border-right: @border-style;
        padding: 10px 20px;
        text-align: left;
        word-wrap: break-word;
        word-break: break-all;
        min-width: 130px;
    }

    th {
        background-color: #f8f8f9;
        font-size: 13px;
    }
}

.keys-table {
    width: 100%;
    margin-top: 15px;
    font-size: 14px;
    border-top: 1px solid #e7e9f0;
    border-left: 1px solid #e7e9f0;
    border-collapse: collapse;

    td,
    th {
        border-bottom: 1px solid #e7e9f0;
        border-right: 1px solid #e7e9f0;
        padding: 10px;
        text-align: left;
    }

    th {
        background-color: #f8f8f9;
        font-size: 13px;
    }
}

.forward-models-select-all {
    font-weight: 500;
    color: #2d8cf0;
}

.inline-form-item {
    margin-bottom: 0;
}

.llm-section-card {
    margin-bottom: 16px;

    /deep/ .ivu-card-head p {
        font-size: 13px;
    }
}

.provider-label {
    display: inline-flex;
    align-items: center;
}

.provider-help-icon {
    margin-left: 4px;
    font-size: 16px;
    color: #2d8cf0;
    vertical-align: middle;
}

.provider-tip-content {
    max-width: 320px;
    white-space: normal;
    line-height: 1.5;
}

.epp-off-hint {
    margin-left: 6px;
    font-size: 12px;
    color: #ff9900;
}

.mt20 {
    margin-top: 20px;
}

// 两列自适应表单网格:条件隐藏的表单项不渲染时,后续项自动顶上来补位,不留空白块
.llm-form-grid {
    display: flex;
    flex-wrap: wrap;

    .llm-form-grid-item {
        box-sizing: border-box;
        width: 50%;
        padding-right: 24px;
    }
}
</style>
