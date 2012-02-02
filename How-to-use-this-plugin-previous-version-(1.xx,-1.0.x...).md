# How to use this plugin on previous version of Redmine. (Such as 1.xx, 1.0.x...) 

Since this Banner plugin requires the Redmine which version is 1.2 or later, previous version of Redmine may not run correctly. <br/> 
In addition to above, this plugin uses the view hook which Redmine itself does not implement yet.
So that this plugin extends Redmine's original app/view/layout/base.rhtml. <br/> 
Extending template is easy but it may be pretty hard to follow latest version of Redmine if something change.<br/>
<br/>
Then I made a request to add new viewhook, at http://www.redmine.org/issues/9915. <br/>
If you think this request is reasonable, please vote above ;-)<br/>


Bannerプラグインは、init.rbに、Redmineバージョン1.2以上、というコードを指定しているため、それより前のバージョンで稼働させようとすると、アプリケーション全体がうまく起動しません。
また、Bannerで仕様している、ヘッダ部分へのメッセージ表示は、**Redmine本体に実装されていないViewHook** を利用しています。
このため、ヘッダ部分の表示を行っている、app/view/layout/base.rhtml を拡張して利用しています。

Redmineのバージョンが上がるたびに、app/view/layout/base.rhtmlに変更が入れば、プラグインもそれに追従しないといけません。
意外に見落としがちなので、Redmine本体に、ViewHookを増やしてもらえるようにリクエストを出しています。

もしよろしかったら、こちらのチケットにVoteしていただければ幸いです。
http://www.redmine.org/issues/9915.


***
## Workaround / 修正方法

Here is a quick workaround to use this plugin on older version of Redmine, such as 1.0.x, 1.1.
 / バージョン1.2より前のRedmineで利用する方法は、下記の通りです。

### 1. Edit redmine_banner/init.rb
Comment out or remove this line.

* requires_redmine :version_or_higher => '1.2.0'

If not, Redmine will be failed to start.

### 2. Copy Redmine/app/view/layouts/base.rhtml to Redmine/vendr/plugins/redmine_banner/app/view/layouts/base.rhtml 

Copy Redmine/app/view/layouts/base.rhtml to Redmine/vendr/plugins/redmine_banner/app/view/layouts/base.rhtml.
You can overwrite the existing redmine_banner/app/view/layouts/base.rhtml.
This template, base.rhtml, should be based on the same version's one for Redmine.  

先にあるものを上書きしてしまってかまいません。
利用しているRedmineのバージョンにマッチしたbase.rhtmlを使うのがポイントです。

### 3. Add a magic spell on redmine_banner/app/view/layout/base.rhtml :)

Add a this line,  **<%= call_hook :view_layouts_base_after_top_menu %>**, just after  &lt;div id=&quot;top-menu&quot;&gt;..&lt;/div&gt; block.

トップメニューを描画する部分の下に、 **<%= call_hook :view_layouts_base_after_top_menu %>** 
という一行を挿入します。
&lt;div id=&quot;top-menu&quot;&gt;..&lt;/div&gt; というトップメニューブロックの直下です。

Exp. / 下記が具体例です。

&lt;div id=&quot;top-menu&quot;&gt;<br/>
    &lt;div id=&quot;account&quot;&gt;<br/>
        <%= render_menu :account_menu -%><br/>
    &lt;/div&gt;<br/>
    <%= content_tag('div', "#{l(:label_logged_as)} #{link_to_user(User.current, :format => :username)}",:id => 'loggedas') if User.current.logged? %><br/>
    <%= render_menu :top_menu if User.current.logged? || !Setting.login_required? -%><br/>
&lt;/div&gt;     <br/>
**<%= call_hook :view_layouts_base_after_top_menu %>**　# This is a magic spell:)<br/>

