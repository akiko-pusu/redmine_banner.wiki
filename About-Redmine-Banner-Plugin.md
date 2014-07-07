※ Now description for the plugin is Japanese only.
For English, please see [plugin information](http://www.redmine.org/plugins/redmine_banner) page on Redmine.org.

Build Status: [![Build Status](https://buildhive.cloudbees.com/job/akiko-pusu/job/redmine_banner/badge/icon)](https://buildhive.cloudbees.com/job/akiko-pusu/job/redmine_banner/)

Redmineを運用する立場で、時々利用者に対して一斉に注意を促したい場合があるため、バナー表示ができるプラグインを作成をしてみました。

私が利用しているPloneというCMSに、アラートメッセージをサイト全ページに渡って表示する、というプラグインがあり、そちらを参考にしてみました。
(Ref. http://plone.org/products/collective.alertviewlet)

![バナープラグインの設定画面と利用例です。](/akiko-pusu/wiki_images/raw/master/redmine_banner.png)

有効そうであれば、国際化対応も行いたいと考えておりますが、テストコードもまだ無く、XSS上のセキュリティ的な配慮も足りていないと思います。

皆さんのご指摘をいただければ幸いです。

## プロジェクトホームページ

ご意見等はこちらのissuesやメッセージからでも問題ありませんが、[r-labs](http://http://www.r-labs.org) さまのご厚意により、Redmine上で開発用のチケット管理をさせていただきます。下記サイトからのご意見ご指摘もどうぞよろしくお願いいたします。

* http://www.r-labs.org/projects/banner