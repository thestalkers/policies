GitHub Cookie - GitHub 文档(function(){
var MODES=["auto","light","dark"],THEMES=["light","dark","dark\_dimmed","dark\_high\_contrast"],D={"colorMode":"auto","lightTheme":"light","darkTheme":"dark"};
var css=D;
try{
var m=document.cookie.match(new RegExp('(?:^|; )'+"color\_mode"+'=([^;]\*)'));
if(m){
var p=JSON.parse(decodeURIComponent(m[1]));
var fMode=function(x){return MODES.indexOf(x)\>-1?x:null;};
var fTheme=function(t){if(!t)return null;if(THEMES.indexOf(t.name)\>-1)return t.name;if(THEMES.indexOf(t.color\_mode)\>-1)return t.color\_mode;return null;};
css={colorMode:fMode(p.color\_mode)||D.colorMode,lightTheme:fTheme(p.light\_theme)||D.lightTheme,darkTheme:fTheme(p.dark\_theme)||D.darkTheme};
}
}catch(e){}
try{
var h=document.documentElement;
var q=window.matchMedia?window.matchMedia('(prefers-color-scheme: dark)'):null;
var apply=function(){
var night=css.colorMode==='auto'?!!(q&&q.matches):css.colorMode==='dark';
var theme=night?css.darkTheme:css.lightTheme;
var mode=theme.indexOf('dark')===0?'dark':'light';
h.setAttribute('data-color-mode',mode);
h.setAttribute('data-'+mode+'-theme',theme);
};
h.setAttribute('data-color-mode-preference',css.colorMode);
h.setAttribute('data-light-theme',css.lightTheme);
h.setAttribute('data-dark-theme',css.darkTheme);
apply();
if(css.colorMode==='auto'&&q){
if(q.addEventListener)q.addEventListener('change',apply);
else if(q.addListener)q.addListener(apply);
}
}catch(e){}
})();

[Skip to main content](#main-content)

[Skip to content](#main-content)

折叠边栏

展开侧边栏

1. [主](/zh)
2. [站点政策](/zh/site-policy)
3. [隐私政策](/zh/site-policy/privacy-policies)
4. GitHub Cookie

[Site policy](/zh/site-policy)
----------

GitHub Cookie
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/privacy-policies/github-cookies)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fprivacy-policies%2Fgithub-cookies.md)

[Cookie](#cookie)
==========

GitHub 高度透明地公开我们将如何使用数据、如何收集数据以及与谁共享数据。 为此，我们提供了此页面，其中详细介绍了我们如何使用 Cookie。

GitHub 使用 Cookie 提供和保护我们的网站，以及分析我们网站的使用情况，以便为您提供良好的用户体验。 如需了解有关 Cookie 的详细信息，以及我们如何以及为何使用 Cookie 和与 Cookie 相关的个人数据，请查看我们的[隐私声明](/zh/site-policy/privacy-policies/github-general-privacy-statement#our-use-of-cookies-and-tracking-technologies)。 可以按照[这些说明](/zh/account-and-profile/how-tos/account-settings/manage-cookie-preferences)随时更改对非基本 Cookie 的首选项。

由于 Cookie 的数量和名称可能会发生变化，下表可能会不时更新。 若要接收对此列表的更新通知，请按照[关于通知](/zh/subscriptions-and-notifications/concepts/about-notifications)中提供的说明进行操作。

|                                   Cookie 提供商                                   |                 Cookie 名称                 |                                              说明                                               |                                 到期\*                                  |
|--------------------------------------------------------------------------------|-------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
|                                     GitHub                                     |           `app_manifest_token`            |                  该 Cookie 在应用部件清单 (Manifest) 流程中得到使用，以便在重定向以获取用户会话期间保持流程状态。                   |                                  五分钟                                  |
|                                     GitHub                                     |               `color_mode`                |                                   此 Cookie 用于指示用户选择的主题首选项。                                    |                                  会话                                   |
|                                     GitHub                                     |               `_device_id`                |                                  出于安全考虑，此 Cookie 用于跟踪已识别的设备。                                  |                                  一年                                   |
|                                     GitHub                                     |               `dotcom_user`               |                                  此 Cookie 用于向我们发出信号，指示用户已登录。                                  |                                  一年                                   |
|                                     GitHub                                     |            `fileTreeExpanded`             |                                    用于指示代码视图中的文件树最后是展开还是折叠的                                    |                                 30 天                                  |
|                                     GitHub                                     |                  `ghcc`                   |                                   此 Cookie 验证用户对 Cookie 的选择                                   |                                 180 天                                 |
|                                     GitHub                                     |                 `_gh_ent`                 |                      该 Cookie 用于多个页面之间的临时应用程序和框架状态，例如，客户在一个多步骤表单中处于哪个步骤。                      |                                  两周                                   |
|                                     GitHub                                     |                `_gh_sess`                 |                      该 Cookie 用于多个页面之间的临时应用程序和框架状态，例如，用户在一个多步骤表单中处于哪个步骤。                      |                                  会话                                   |
|                                     GitHub                                     |             `gist_oauth_csrf`             |                       此 Cookie 由 Gist 设置，以确保启动 OAuth 流的用户与完成它的用户是同一用户。                        |                            验证 OAuth 状态后删除                             |
|                                     GitHub                                     |            `gist_user_session`            |                                 此 Cookie 由 Gist 在单独主机上运行时使用。                                  |                                  两周                                   |
|                                     GitHub                                     |           `has_recent_activity`           |                                此 Cookie 用于防止向最近访问过应用的用户显示安全间隙。                                |                                  一小时                                  |
|                                     GitHub                                     |               `__Host-ghlw`               |                          此 Cookie 用于确保在您做出更改后，您的后续请求看到的是该更改，而不是过时数据。                          |                                  会话                                   |
|                                     GitHub                                     |   `__Host-gist_user_session_same_site`    |                    此 Cookie 设置为确保支持 SameSite Cookie 的浏览器可以检查请求是否来自 GitHub。                    |                                  两周                                   |
|                                     GitHub                                     |      `__Host-user_session_same_site`      |                    此 Cookie 设置为确保支持 SameSite Cookie 的浏览器可以检查请求是否来自 GitHub。                    |                                  两周                                   |
|                                     GitHub                                     |                `logged_in`                |                                  此 Cookie 用于向我们发出信号，指示用户已登录。                                  |                                  一年                                   |
|                                     GitHub                                     |       `marketplace_repository_ids`        |                                 该 Cookie 用于 Marketplace 安装流程。                                 |                                  一小时                                  |
|                                     GitHub                                     |     `marketplace_suggested_target_id`     |                                 该 Cookie 用于 Marketplace 安装流程。                                 |                                  一小时                                  |
|                                     GitHub                                     |       `notifications_web_disabled`        |                     此 Cookie 会缓存 Web 通知是否已禁用的状态，以便在无需额外查找的情况下呈现全局导航通知指示器。                     |                                  一个月                                  |
|                                     GitHub                                     |                  `_octo`                  |                        此 Cookie 用于会话管理，包括动态内容缓存、条件功能访问、支持请求元数据和第一方分析。                         |                                  一年                                   |
|                                     GitHub                                     |          `org_transform_notice`           |                                    此 Cookie 用于在组织转换期间提供通知。                                    |                                  一小时                                  |
|                                     GitHub                                     |        `private_mode_user_session`        |                                此 Cookie 用于 Enterprise 身份验证请求。                                 |                                  两周                                   |
|                                     GitHub                                     |             `saml_csrf_token`             |                            此 Cookie 由 SAML 身份验证路径方法设置，以将令牌与客户端相关联。                            |                          直到用户关闭浏览器或完成身份验证请求                           |
|                                     GitHub                                     |         `saml_csrf_token_legacy`          |                            此 Cookie 由 SAML 身份验证路径方法设置，以将令牌与客户端相关联。                            |                          直到用户关闭浏览器或完成身份验证请求                           |
|                                     GitHub                                     |             `saml_return_to`              |                       此 Cookie 由 SAML 身份验证路径方法设置，以在 SAML 身份验证循环期间维持状态。                        |                          直到用户关闭浏览器或完成身份验证请求                           |
|                                     GitHub                                     |          `saml_return_to_legacy`          |                       此 Cookie 由 SAML 身份验证路径方法设置，以在 SAML 身份验证循环期间维持状态。                        |                          直到用户关闭浏览器或完成身份验证请求                           |
|                                     GitHub                                     |           `show_cookie_banner`            |                               根据客户端的区域设置，用于确定是否应显示 Cookie 同意横幅                                |                                  会话                                   |
|                                     GitHub                                     |            `social_csrf_token`            |                           此 Cookie 由社交发起路径设置，用于确保启动流的用户与完成流的用户为同一人。                           |                                 5 分钟                                  |
|                                     GitHub                                     |                   `tz`                    |                                  此 Cookie 允许我们根据你的时区自定义时间戳。                                   |                                  会话                                   |
|                                     GitHub                                     |              `user_session`               |                                       此 Cookie 用于使你登录。                                        |                                  两周                                   |
|        [HockeyStack](https://www.hockeystack.com/legal/privacy-policy)         |`HockeyStack_Website_Tracking_Fingerprint` |                          此 Cookie 用于分析目的，可存储并跟踪用户在 GitHub 资源站点的访问记录                           |                          直到用户关闭浏览器或完成身份验证请求                           |
|           [微软](https://privacy.microsoft.com/en-us/privacystatement)           |               `ai_session`                |                                  Application Insights 会话 ID                                   |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                 `ai_user`                 |                                  Application Insights 用户 ID                                   |                                 30 分钟                                 |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                 `ANONCHK`                 |                               此 Microsoft Clarity Cookie 监视网站性能                               |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |             `isFirstSession`              |                                   此 Cookie 将在用户选择加入保存信息时使用                                    |                                  会话                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                   `MSO`                   |                                         此 Cookie 标识会话                                         |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                   `MC1`                   |                                   此 Cookie 用于广告、站点分析和其他运营目的                                   |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                   `MR`                    |                               此 Cookie 检查是否延长 MUID Cookie 的生存期                                |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                  `MSFPC`                  |                                   此 Cookie 用于广告、站点分析和其他运营目的                                   |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                  `MUID`                   |                        此 Cookie 存储必应的访问者 ID。 此 Cookie 用于广告、站点分析和其他运营目的                        |                                 13 个月                                 |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                   `SM`                    |                               此 Cookie 用于跨 Microsoft 域同步 MUID。                                |                                  会话                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                 `_uetsid`                 |                                   此 Cookie 用于分析以存储和跟踪跨站点的访问                                   |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                 `_uetvid`                 |                                  此 Cookie 用于必应广告以存储和跟踪跨网站的访问                                  |                                 13 个月                                 |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |              `X-FD-FEATURES`              |                                  此 Cookie 用于跟踪分析并在网站上均匀分布负载                                   |                                  一年                                   |
|       [Microsoft](https://privacy.microsoft.com/en-us/privacystatement)        |                `X-FD-Time`                |                                  此 Cookie 用于跟踪分析并在网站上均匀分布负载                                   |                                  一年                                   |
|               [Adobe](https://www.adobe.com/privacy/policy.html)               |                `aam_uuid`                 |                                        此 Cookie 是受众管理器                                        |                                 13 个月                                 |
|               [Adobe](https://www.adobe.com/privacy/policy.html)               |             `mboxEdgeCluster`             |                此 Cookie 由 Adobe Target 负载均衡器使用。 Adobe Target 用于确定要向访问者显示的目标内容                 |                                 13 个月                                 |
|               [Adobe](https://www.adobe.com/privacy/policy.html)               |`AMCV_EA76ADE95776D2EC7F000101%40AdobeOrg` |                                 用于跟踪和分析网站上的用户活动的 Adobe Cookie                                 |                                 13 个月                                 |
|               [Adobe](https://www.adobe.com/privacy/policy.html)               |`AMCVS_EA76ADE95776D2EC7F000101%40AdobeOrg`|                                 用于跟踪和分析网站上的用户活动的 Adobe Cookie                                 |                                  会话                                   |
|               [Adobe](https://www.adobe.com/privacy/policy.html)               |                `at_check`                 |                                 用于支持新产品客户的转化跟踪的 Adobe Target                                  |                                  会话                                   |
|               [Adobe](https://www.adobe.com/privacy/policy.html)               |                  `mbox`                   |                                   用于存储会话 ID 的 Adobe Target                                    |                                 13 个月                                 |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                  `_cs_c`                  |                                同意状态：介于 0 和 3 之间的数字。 用于捕获网页上的分析                                |                                 13 个月                                 |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                `_cs_cvars`                |                                      此 Cookie 用于捕获网页上的分析                                      |                                  会话                                   |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                 `_cs_id`                  |                               包含：用户 ID、用户创建时间戳（以秒为单位）、此用户的访问次数                                |                                 13 个月                                 |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                  `_cs_s`                  |                                        当前会话的页面浏览量和记录状态                                        |                                  一年                                   |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                `__CT_Data`                |                                   此 Cookie 用于计算来宾的页面浏览或访问次数                                   |                                  一年                                   |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                 `_CT_RS_`                 |                                      此 Cookie 用于捕获网页上的分析                                      |                                  一年                                   |
|     [Contentsquare](https://go.contentsquare.com/en/tracking-tag-cookies)      |                  `WRUID`                  |                                         此 Cookie 用于分析                                         |                                  一年                                   |
|             [Facebook](https://www.facebook.com/policies/cookies/)             |                  `_fbc`                   |                          此 Cookie 用于个性化内容（包括广告）、衡量广告、生成分析并提供更安全的体验。                           |                                 90 天                                  |
|             [Facebook](https://www.facebook.com/policies/cookies/)             |                  `_fbp`                   |                          此 Cookie 用于个性化内容（包括广告）、衡量广告、生成分析并提供更安全的体验。                           |                                 90 天                                  |
|             [Facebook](https://www.facebook.com/policies/cookies/)             |                   `fr`                    |                            此 Cookie 用作用于提供、衡量和改进广告相关性的主要广告 Cookie。                            |                                 90 天                                  |
|             [Facebook](https://www.facebook.com/policies/cookies/)             |                   `wd`                    |                                    此 Cookie 用于为设备屏幕提供最佳体验。                                    |                                  7 天                                  |
|             [Facebook](https://www.facebook.com/policies/cookies/)             |                   `oo`                    |                          此 Cookie 是由访问数字广告联盟并选择退出的用户设置的选择退出 Cookie。                           |                                  5 年                                  |
|[Fullstory](https://help.fullstory.com/hc/en-us/articles/360020623394-GDPR-FAQs)|                 `fs_uid`                  |                                      此 Cookie 用于跟踪与页面的交互                                      |                                  一年                                   |
|                 [Google](https://policies.google.com/privacy)                  |                 `_gcl_au`                 |                         此 Cookie 由 Google AdSense 用来试验使用其服务的网站上的广告效率。                         |                                 90 天                                  |
|                 [Google](https://policies.google.com/privacy)                  |                   `id`                    |                           此 Cookie 用于生成网站访问者兴趣的配置文件，并在其他站点上显示相关广告。                            |“OPT\_OUT：固定到期时间（2030 年 11 月 9 日）：非 OPT\_OUT：欧洲经济区、英国 13 个月，其他地区 24 个月”|
|                 [Google](https://policies.google.com/privacy)                  |                   `IDE`                   |                           此 Cookie 用于生成网站访问者兴趣的配置文件，并在其他站点上显示相关广告。                            |                      “欧洲经济区、英国 13 个月；其他地区 24 个月”                      |
|                 [Google](https://policies.google.com/privacy)                  |                  `lsid`                   |                      此 Cookie 用于提供有关最终用户如何使用网站以及最终用户在访问网站之前可能看到的任何广告的信息。                      |                                 90 天                                  |
|                 [Google](https://policies.google.com/privacy)                  |                   `NID`                   |                           此 Cookie 用于生成网站访问者兴趣的配置文件，并在其他站点上显示相关广告。                            |                                 90 天                                  |
|                 [Google](https://policies.google.com/privacy)                  |                  `PREF`                   |                           此 Cookie 用于生成网站访问者兴趣的配置文件，并在其他站点上显示相关广告。                            |                                 90 天                                  |
|                 [Google](https://policies.google.com/privacy)                  |                  `SSID`                   |                      此 Cookie 用于提供有关最终用户如何使用网站以及最终用户在访问网站之前可能看到的任何广告的信息。                      |                                 90 天                                  |
|                 [Google](https://policies.google.com/privacy)                  |                 `SAPISID`                 |                           此 Cookie 用于生成网站访问者兴趣的配置文件，并在其他站点上显示相关广告。                            |                                 90 天                                  |
|                 [Google](https://policies.google.com/privacy)                  |               `test_cookie`               |                              此 Cookie 用于确定网站访问者的浏览器是否支持 Cookie。                               |                                 90 天                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                 `bcookie`                 |                       此 Cookie 是浏览器标识符 Cookie，用于唯一标识访问领英的设备以检测平台上的滥用行为。                       |                                  一年                                   |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                 bscookie                  |                               此 Cookie 用于记住已登录用户已通过双重身份验证进行验证。                                |                                  一年                                   |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                    `u`                    |                              此 Cookie 用于提供一个平台，使广告商能够跨多个设备跟踪用户。                               |                                 3 个月                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |            `UserMatchHistory`             |                           此 Cookie 用于跟踪访问者，以便可以根据访问者的偏好设置显示更相关的广告。                            |                                  一个月                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |               `JSESSIONID`                |                                 此 Cookie 用于跨网站请求伪造 (CSRF) 保护。                                 |                                  会话                                   |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                  `lang`                   |                        此 Cookie 用于记住用户的语言设置，确保 领英.com 以用户在其设置中选择的语言显示。                        |                                  会话                                   |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                  `lidc`                   |                                      此 Cookie 用于协助数据中心选择                                      |                                 24 小时                                 |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                  `sdsc`                   |                 此 Cookie 用于数据库路由，以确保在进行更改时所有数据库的一致性，并确保用户输入的内容在提交后立即可供提交用户使用。                 |                                  会话                                   |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                  `li_gc`                  |                            此 Cookie 用于存储有关将 Cookie 用于非必要目的的访问者同意。                             |                                 6 个月                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                  `li_mc`                  |             此 Cookie 用作临时缓存，以避免数据库查询成员对非基本 Cookie 使用的同意，并用于在客户端保留同意信息以在客户端强制执行同意。             |                                 6 个月                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |          `AnalyticsSyncHistory`           |                       此 Cookie 用于存储与 lms\_analytics Cookie 同步的时间有关的信息。                        |                                 30 天                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                 `lms_ads`                 |                              此 Cookie 用于在领英以外的网站上识别领英成员以进行广告投放。                               |                                 30 天                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |              `lms_analytics`              |                               此 Cookie 用于在领英以外的网站上识别领英成员以进行分析。                                |                                 30 天                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                `li_fat_id`                |                                    此 Cookie 用于转化跟踪、重定向和分析。                                    |                                 30 天                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                 `li_sugr`                 |                                   此 Cookie 用于对用户的标识进行概率匹配。                                    |                                 90 天                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                    `U`                    |                                      此 Cookie 用作浏览器标识符。                                       |                                 3 个月                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |   BizographicsOptOutBizographicsOptOut    |                                   此 Cookie 用于确定非成员的选择退出状态。                                    |                                 10 年                                  |
|              [领英](https://www.linkedin.com/legal/privacy-policy)               |                `li_giant`                 |                                       此 Cookie 用于转化跟踪。                                        |                                  7 天                                  |
|                [Quantcast](https://www.quantcast.com/privacy/)                 |                  `cref`                   |                                  此 Cookie 用于市场和受众细分以及定向广告服务。                                  |                                 13 个月                                 |
|                [Quantcast](https://www.quantcast.com/privacy/)                 |                    `d`                    |                                  此 Cookie 用于市场和受众细分以及定向广告服务。                                  |                                 3 个月                                  |
|                [Quantcast](https://www.quantcast.com/privacy/)                 |                   `mc`                    |                               此 Cookie 用于跟踪有关网站访问者如何使用网站的匿名信息。                                |                                 13 个月                                 |
| [Yahoo](https://policies.yahoo.com/us/en/yahoo/privacy/index.htm?redirect=no)  |                   `A3`                    |                                       此 Cookie 用于搜索和广告。                                       |                                  一年                                   |
| [Yahoo](https://policies.yahoo.com/us/en/yahoo/privacy/index.htm?redirect=no)  |                    `b`                    |此 Cookie 收集与访问者的网站访问相关的匿名数据，例如访问次数、网站平均停留时间以及加载了哪些页面。 注册的数据用于对用户的兴趣和人口统计配置文件进行分类，以根据访问者自定义网站内容。|                                  一年                                   |

(\*) 上面列出的 Cookie 的到期日期通常按滚动方式应用。
