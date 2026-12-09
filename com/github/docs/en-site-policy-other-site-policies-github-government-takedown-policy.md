GitHub Government Takedown Policy - GitHub Docs(function(){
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

Collapse sidebar

Expand sidebar

1. [Home](/en)
2. [Site policy](/en/site-policy)
3. [Other Site Policies](/en/site-policy/other-site-policies)
4. GitHub Government Takedown Policy

[Site policy](/en/site-policy)
----------

In this article

GitHub Government Takedown Policy
==========

Copy markdown

Copy markdownUse with any LLM[View as Markdown (opens in new tab)Open page in another tab](/api/article/body?pathname=/en/site-policy/other-site-policies/github-government-takedown-policy)[Ask Copilot (opens in new tab)Open directly in Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fen%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

In this article
----------

* [What is this?](#what-is-this)

* [How to submit a government takedown request](#how-to-submit-a-government-takedown-request)

* [What happens when we receive a complete takedown request from a government?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [Why do we publicly post takedown notices?](#why-do-we-publicly-post-takedown-notices)

* [What does it mean if we post a notice in our gov-takedowns repository?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [Government takedowns based on violations of GitHub's Terms of Service](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [Transparency reporting](#transparency-reporting)

[What is this?](#what-is-this)
----------

From time to time, GitHub receives requests from governments to remove content that has been declared unlawful in their local jurisdiction. Although we may not always agree with those laws, we may need to block content if we receive a complete request from a government official so that our users in that jurisdiction may continue to have access to GitHub to collaborate and build software.

[How to submit a government takedown request](#how-to-submit-a-government-takedown-request)
----------

If you are a government official and wish to request the removal of content under this policy, you can submit your request using our [Government Takedown Requests Form](https://support.github.com/contact/government-takedown).

To count as complete, a request must

* come from a relevant, official government agency
* identify illegal content
* specify the source of illegality in that jurisdiction (law or court order).

[What happens when we receive a complete takedown request from a government?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

When we receive a notice from a relevant, official government agency that identifies illegal content and specifies the source of the illegality, we

* notify the affected users of the specific content that allegedly violates the law, and that this is a legal takedown request
* allow the affected users to appeal the decision as part of that notification
* limit the geographic scope of the takedown when possible and include that as part of the notification
* post the official request that led to the takedown in our public [gov-takedowns repository](https://github.com/github/gov-takedowns).

[Why do we publicly post takedown notices?](#why-do-we-publicly-post-takedown-notices)
----------

We are concerned about Internet censorship, and believe that transparency on a specific and ongoing level is essential to good governance. By publicly posting the notices, we can better inform the public about what content is being withheld from GitHub, and why. We post takedown notices to document their potential to chill speech.

[What does it mean if we post a notice in our gov-takedowns repository?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

It means that we received the notice on the indicated date. It does *not* mean that the content was unlawful or wrong. It does *not* mean that the user identified in the notice has done anything wrong. We don't make or imply any judgment about the merit of the claims they make. We post these notices and requests only for informational purposes.

[Government takedowns based on violations of GitHub's Terms of Service](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

In some cases, GitHub receives reports from government officials of violations of GitHub's Terms of Service. We process those violations as we would process a Terms-of-Service violation reported by anyone else. However, we notify the affected users that the report came from a government and, as with any other case, allow them the opportunity to appeal.

[Transparency reporting](#transparency-reporting)
----------

In addition to posting government takedown notices in our `github/gov-takedowns` repository, we report on them in our transparency report. We also track and report in our transparency report on government takedowns based on violations of GitHub's Terms of Service.
