<html><head></head><body><h1>Permissions</h1>
<p>The server owner decides which roles can use which parts of the bot with <code>/permissions</code>.</p>
<h2>The rules</h2>
<ul>
<li><strong>Administrators always have access to everything.</strong></li>
<li>For each feature below, you can allow any number of roles (up to 25).</li>
<li>A feature with <strong>no roles assigned is administrators only</strong>. Nothing is open to other roles until you assign some.</li>
<li><code>/permissions</code> itself is administrators only, so the owner cannot lock themselves out.</li>
</ul>
<h2>Using the dashboard</h2>
<ol>
<li>Run <code>/permissions</code>. The message lists every feature and who can currently use it.</li>
<li>Pick a feature from the dropdown.</li>
<li>Select the roles that should have access. Your selection <strong>replaces</strong> the current list.</li>
<li>Press <strong>Administrators only</strong> to reset a feature, or <strong>Back</strong> to return.</li>
</ol>
<h2>Features</h2>

Feature | Commands it controls
-- | --
Setup wizard | /setup
YouTube notifications | /youtube
Level rewards | /levelrole /levelrole_remove
Custom commands | /command_add /command_remove
XP adjustments | /add_xp /remove_xp
Token adjustments | /tokens_add /tokens_remove /tokens_set
Answers (auto-replies) | /answers
Moderation | /warn /warnings /clearwarnings /timeout /untimeout /kick /ban /unban /purge /modlog /timeoutrole
Welcome and autorole | /welcome
Role menus | /rolemenu


<p>A role you allow can use the matching dashboards fully (add, edit and remove). Only grant a feature to roles you trust with it. For example, Custom commands and Answers let that role make the bot say things publicly.</p>
<h2>Open to everyone</h2>
<p>These are not restricted by <code>/permissions</code>:</p>
<p><code>/ping</code> <code>/bot_status</code> <code>/xp</code> <code>/rank</code> <code>/xp_top</code> <code>/inspect_xp</code> <code>/levelrole_list</code> <code>/tokens</code> <code>/tokens_top</code> <code>/command_list</code> <code>/command_help</code> <code>/youtube_preview</code>, and using <code>!commands</code>, Answers and role menu buttons.</p>
<h2>Permissions are not Discord permissions</h2>
<p><code>/permissions</code> controls who may <strong>ask the bot</strong> to do something. The bot still needs the real Discord permission to carry it out (for example Ban Members for <code>/ban</code>). See <a>Getting Started</a>.</p></body></html>