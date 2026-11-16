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
/**
* Copyright (c) 2021 The BFE Authors.
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
*     http://www.apache.org/licenses/LICENSE-2.0
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* limitations under the License.
*/
<template>
  <div v-if="!node.children" class="navItem">
    <MenuItem :name="node.id"
      ><Icon :custom="navIcon[node.id]" />{{ $t(`nav.${node.text}`) }}</MenuItem
    >
  </div>
  <div v-else>
    <Submenu :name="node.id">
      <template slot="title"
        ><Icon
          :custom="navIcon[node.id]"
        />{{ $t(`nav.${node.text}`) }}</template
      >
      <navItem
        v-for="t in node.children"
        :key="t.id"
        :name="t.id"
        :node="t"
      ></navItem>
    </Submenu>
  </div>
</template>

<script>
export default {
    name: 'navItem',
    data() {
        return {
            navIcon: {
                'Provider.list': 'ivu-icon-ios-cloud',
                'ProviderManage': 'ivu-icon-ios-cloud',

                'certs.list': 'iconfont icon-cert',
                'CertsManage': 'iconfont icon-cert',
                'CertificateManage': 'iconfont icon-cert',

                'user.list': 'iconfont icon-user',
                'UserManage': 'iconfont icon-user',

                'APIKey.list': 'ivu-icon-ios-key',
                'APIKeyManage': 'ivu-icon-ios-key',

                'BatchTask.list': 'ivu-icon-ios-archive',
                'BatchTaskManage': 'ivu-icon-ios-archive',

                'QuotaControl.list': 'ivu-icon-md-apps',

                'ai_route.list.admin': 'iconfont icon-zhuanfa',

                'Entity.list': 'ivu-icon-ios-settings',
                'EntityManage': 'ivu-icon-ios-settings',

                'consumer.admin.list': 'ivu-icon-md-people',
                'ConsumerManage': 'ivu-icon-md-people',

                'route.admin.list': 'ivu-icon-ios-cube',
                'RouteManage': 'ivu-icon-ios-cube',

                'resource.admin.list': 'ivu-icon-md-appstore',
                'ResourceManage': 'ivu-icon-md-appstore',

                'AICluster.list': 'iconfont icon-jiqun',
                'AIClusterManage': 'iconfont icon-jiqun',
                'AIGatewayClusterManage': 'iconfont icon-jiqun',

                'AdvanceRouteRule.list': 'iconfont icon-zhuanfa',
                'AdvanceRouteRuleManage': 'iconfont icon-zhuanfa',
                'RouteTableManage': 'iconfont icon-zhuanfa',

                'FeatureEnhance.list': 'ivu-icon-ios-color-wand',
                'FeatureEnhanceManage': 'ivu-icon-ios-color-wand',
                'AICacheRule.list': 'ivu-icon-ios-flash',
                'AICacheRuleManage': 'ivu-icon-ios-flash',
                'TrafficMirrorRule.list': 'ivu-icon-ios-copy',
                'TrafficMirrorRuleManage': 'ivu-icon-ios-copy',
                'IntentConfig.list': 'ivu-icon-ios-chatbubbles',
                'IntentConfigManage': 'ivu-icon-ios-chatbubbles',
                'AIContextRule.list': 'ivu-icon-ios-crop',
                'AIContextRuleManage': 'ivu-icon-ios-crop',

                'EppPool.list': 'iconfont icon-jiqun',
                'ModelPrice.list': 'ivu-icon-logo-yen',

                'report.list': 'ivu-icon-ios-stats',

                'OperationLog.list': 'ivu-icon-md-list-box',

                'systemSecurity.admin.list': 'ivu-icon-ios-lock',
                'SystemSecurityManage': 'ivu-icon-ios-lock',
                'ReencryptSweep.list': 'ivu-icon-ios-lock',
                'ReencryptSweepManage': 'ivu-icon-ios-lock',

                // 访问日志：按 Header 维度做流量分析，取「文档列表」图标区分于密钥收敛
                'AccessLog.list': 'ivu-icon-ios-list-box',
                'AccessLogManage': 'ivu-icon-ios-list-box',
            }
        };
    },
    props: {
        node: {
            type: Object,
            default() {
                return {};
            }
        }
    },
    methods: {}
};
</script>
