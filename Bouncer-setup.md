Tiarra を経由して IRC サーバーにつなぐときに、CayenChat のアイコン（CTCP AVATAR）をほかの利用者に見つけてもらうための設定例です。サーバーの文字コードが UTF-8 でも ISO-2022-JP（IRCnet など）でも、Tiarra 側の設定が要ります。

> これは設定例です。Tiarra の動作は保証しません。下の内容は、Tiarra（topia/tiarra d562727）をローカルの試験用サーバーにつないで確かめました（2026-10-19）。

## なぜ Tiarra 側の設定が要るのか
CayenChat は、アイコンを共有していると、実名の先頭に目印を付けます。ほかの CayenChat は、WHO や WHOIS の返事に入る実名の目印を見て、CTCP AVATAR で画像の URL を問い合わせます。

Tiarra はサーバーへの接続に自分の設定の実名（`name`）を使います。CayenChat が送った実名はサーバーに届きません。そのため、目印は Tiarra の `name` に書く必要があります。

## 1. 実名に目印を付ける
付ける目印は、そのネットワークの文字コードで変わります。CayenChat が直接つなぐときに付けるのと同じものです。

| サーバーの文字コード | 目印 | 読むクライアント |
| --- | --- | --- |
| UTF-8 など（ISO-2022-JP 以外） | KVIrc の目印 `0x03 '4' 0x0F` | CayenChat と KVIrc |
| ISO-2022-JP | 見えない目印 `0x02 0x16 0x16 0x02`（#490） | CayenChat |

どちらも生の制御コードで、ほかのクライアントでは何も見えません（書式の指定として扱われます）。Tiarra の設定ファイルでは、`%CODE{ ... }EDOC%` に Perl の式を書くと、その結果が値に入ります。これを使って、生の制御コードを書きます。

```
# UTF-8 のサーバー
libera {
  server: irc.libera.chat 6667
  name: %CODE{"\x034\x0f"}EDOC%あなたの名前
}

# ISO-2022-JP のサーバー
ircnet {
  server: irc.ircnet.ne.jp 6667
  name: %CODE{"\x02\x16\x16\x02"}EDOC%あなたの名前
}
```

- **ネットワークのブロックごとに書きます。** ないときは `general` の `name` が使われますが、目印は `general` には書かないでください。ISO-2022-JP のネットワークに KVIrc の目印（0x0F を含む）が送られると、LimeChat などが不安定になることがあります。
- 試験では、`server-out-encoding: utf8` で `USER` の実名が `03 34 0F` に続く UTF-8 の名前として、`server-out-encoding: jis` で `02 16 16 02` に続く ISO-2022-JP の名前として送られました（Debian 13 の `tiarra` パッケージでも同じ）。
- 反映されるのは、Tiarra がサーバーにつなぎ直したときです。

**#490 が入る前の CayenChat** は、この見えない目印を読みません。それまでは、代わりに文字の目印を書いてください（ほかのクライアントには、この 9 文字がそのまま見えます）。

```
  name: \x034\x03あなたの名前
```

## 2. CTCP AVATAR に Tiarra が答える（任意）
Tiarra に AVATAR に答えるモジュールを足すと、CayenChat を閉じているときや、ほかのクライアントでつないでいるときも、Tiarra が画像の URL を答えます。

次の内容を `CTCP/Avatar.pm` として保存します。置き場所は、Tiarra の入れ方によって変わります。

- **ソースから入れた Tiarra**：Tiarra のディレクトリの `module/CTCP/Avatar.pm`。
- **Debian の `tiarra` パッケージ**：パッケージのファイル（`/usr/share/tiarra/module/`）には足さず、自分のディレクトリに置きます。
  1. `~/.tiarra/module/CTCP/Avatar.pm` に保存します。
  2. Perl がそこを探すように、環境変数 `PERL5LIB` を付けて起動します。
     ```
     PERL5LIB=$HOME/.tiarra/module tiarra
     ```
     `/usr/bin/tiarra` は `~/.tiarra`（`TIARRADIR`）に移って `/usr/share/tiarra/tiarra` を動かすだけのスクリプトなので、環境変数はそのまま引き継がれます。systemd などから起動している場合は、そちらの設定に `PERL5LIB` を足してください。
  - Debian 13 の `tiarra` 20100212+r39209-9 で、この方法でモジュールが読み込まれ、AVATAR に答えることを確かめました。

```perl
# -----------------------------------------------------------------------------
# CTCP AVATAR に、設定した画像の URL で答える。
# -----------------------------------------------------------------------------
package CTCP::Avatar;
use strict;
use warnings;
use base qw(Module);
use CTCP;
use Multicast;

sub message_arrived {
    my ($this, $msg, $sender) = @_;

    if ($sender->isa('IrcIO::Server') &&
	$msg->command eq 'PRIVMSG' &&
	defined $msg->nick) {

	my $ctcp = CTCP::extract($msg);
	if (defined $ctcp && $ctcp =~ /^AVATAR\s*$/i) {
	    my $url = $this->config->url;
	    my $last = $sender->remark('last-ctcp-avatar-replied');
	    if (defined $url && $url ne '' &&
		(!defined $last || time - $last > ($this->config->interval || 3))) {
		$sender->send_message(CTCP::make(
		    "AVATAR $url",
		    scalar Multicast::detach($msg->nick)));
		$sender->remark('last-ctcp-avatar-replied', time);
	    }
	    # クライアントには渡さない（クライアントも答えて返事が二重になるのを防ぐ）。
	    return undef;
	}
    }

    $msg;
}

1;

=pod
info: CTCP AVATAR に、設定した画像の URL で答える。
default: off

# 前回の返事から、この秒数がたつまでは答えない。
interval: 3

# 答える画像の URL。
url: https://example.com/avatar.png
=cut
```

設定ファイルに次を足します。

```
+ CTCP::Avatar {
  url: https://example.com/avatar.png
}
```

- `url` には、CayenChat の「アイコンを共有」に設定しているのと同じ、`https://` の画像の URL を書きます。
- 試験では、`:alice!a@h PRIVMSG tiarra :\x01AVATAR\x01` に対して、`NOTICE alice :\x01AVATAR https://example.com/avatar.png\x01` を返しました。
- 問い合わせはクライアントに渡しません。そのため CayenChat は答えず、返事が二重になりません。クライアントを接続した状態での動きは、まだ確かめていません。
- 返事の間隔は、Tiarra の CTCP::UserInfo などと同じく `interval` 秒です。

## 3. CayenChat 側の設定
- サーバーの設定の IRCv3 タブで、CTCP AVATAR の交換をオンにします。ほかの人のアイコンを受け取るのに必要です。
- 2. のモジュールを使うなら、CayenChat の「アイコンを共有」はオンでもオフでもかまいません。
- 2. のモジュールを使わないなら、CayenChat の「アイコンを共有」をオンにします。CayenChat がつないでいる間だけ、CayenChat が答えます。

## soju の場合
soju も、クライアントが送った実名をサーバーに渡しません。UTF-8 のネットワークでも ISO-2022-JP のネットワークでも、1. の表の目印をネットワークごとに設定します。soju はネットワークごとの実名を、`network update <ネットワーク名> -realname <実名>` か、クライアントからの `SETNAME` で設定します。生の制御コードを打ち込める方法がなければ、文字の目印 `\x034\x03` を使ってください（読むのは CayenChat だけで、ほかのクライアントにはこの 9 文字がそのまま見えます）。サーバーが `setname` に対応していない IRCnet では、soju がサーバーとの接続を一度つなぎ直します。soju には AVATAR に答える機能はないので、CayenChat の「アイコンを共有」をオンにします。
