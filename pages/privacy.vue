<template>
  <main class="privacy">
    <AppSubHeader title="プライバシーポリシー" />

    <section class="privacy-main">
      <AppContainer small>
        <AppContentTopCard class="privacy-main__card">
          <article class="prose max-w-none">
            <p class="privacy-main__updated">最終更新日：2026年12月28日</p>

            <h2>適用範囲</h2>
            <p>
              本ポリシーは、PortalDots 開発チーム（PortalDots Dev
              Team）が運営する PortalDots
              公式サイト（<code>www.portaldots.com</code>）およびオンラインデモ（<code>demo.portaldots.com</code>）における情報の取り扱いを定めています。
            </p>
            <p>
              利用者が自身のサーバーに設置して運用する PortalDots
              本体での情報の取り扱いには本ポリシーは適用されません。各運営主体が定めるプライバシーポリシーをご確認ください。
            </p>

            <h2>アクセス解析について</h2>
            <p>
              本サイトでは、ページの利用状況やダウンロード数を把握し開発・改善に役立てるため、PortalDots
              開発チームが管理する独自のアクセス解析サーバー（<code
                >soji.dev</code
              >
              ドメイン配下）へ匿名化された統計情報を送信しています。
            </p>

            <h3>Cookie とブラウザの保存領域</h3>
            <p>
              このアクセス解析では、Cookie、<code>localStorage</code>、<code
                >sessionStorage</code
              >
              を一切使用しません。
            </p>

            <h3>収集する情報</h3>
            <ul>
              <li>
                閲覧ページの URL（<code>utm_</code>
                で始まる計測用パラメータ以外のクエリ文字列とフラグメントは除去します）
              </li>
              <li>ページタイトル</li>
              <li>
                参照元（リファラー）の
                URL（同じく不要なクエリ文字列とフラグメントは除去します）
              </li>
              <li>外部リンクのクリック先 URL</li>
              <li>
                ダウンロードページでのリリースファイル（ZIP）のダウンロード実行およびバージョン情報
              </li>
              <li>画面解像度とブラウザの言語設定（先頭の言語コードのみ）</li>
              <li>ページの滞在時間</li>
              <li>
                User-Agent から抽出した OS、端末種別、ブラウザ種別（生の
                User-Agent 文字列は保存しません）
              </li>
              <li>
                Cloudflare が付与する国コード（都市や緯度・経度は保存しません）
              </li>
              <li>訪問数を集計するための日次ハッシュ値</li>
            </ul>
            <p>
              日次ハッシュ値は、IP
              アドレス、User-Agent、および日本時間で毎日切り替わるソルトから生成した一方向ハッシュです。生の
              IP
              アドレスは保存せず、ソルトは当日と前日のみ保持するため、日をまたいで同一の訪問者を追跡できません。
            </p>

            <h3>保存先と保持期間</h3>
            <p>
              収集した解析データは、PortalDots 開発チームが管理する Cloudflare,
              Inc.（アメリカ合衆国）のクラウド基盤（Cloudflare
              Workers、Queues、D1、R2）に保存します。イベントデータの保持期間は
              25
              か月です。保持期間を過ぎたデータは月次集計にまとめたうえで自動削除します。
            </p>
            <p>
              解析データを第三者へ提供・販売することや、広告目的の追跡、他社サイトをまたいだ行動追跡に利用することはありません。
            </p>

            <h3>Cloudflare Web Analytics について</h3>
            <p>
              本サイトの配信に利用している Cloudflare（Cloudflare, Inc.）の
              Cloudflare Web Analytics が有効になっている期間中は、Cookie
              を使用しない形でページ閲覧数や表示速度などのパフォーマンス指標が集計される場合があります。Cloudflare
              による情報の取り扱いについては、
              <a
                href="https://www.cloudflare.com/privacypolicy/"
                target="_blank"
                rel="noopener noreferrer"
              >
                Cloudflare のプライバシーポリシー
              </a>
              をご確認ください。
            </p>

            <h2>お問い合わせ時の情報の取り扱い</h2>
            <p>
              メールや各種窓口からお問い合わせいただいた際に提供いただいた連絡先や内容は、お問い合わせへの対応にのみ使用します。
            </p>

            <h2>運営者・お問い合わせ先</h2>
            <p>
              本ポリシーや PortalDots
              公式サイトに関するご質問は、以下の窓口までご連絡ください。
            </p>
            <ul>
              <li>運営者：PortalDots 開発チーム（PortalDots Dev Team）</li>
              <li>
                メールアドレス：
                <a href="mailto:support@portaldots.com">
                  support@portaldots.com
                </a>
              </li>
              <li>
                GitHub：
                <a
                  href="https://github.com/portaldots/PortalDots"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  github.com/portaldots/PortalDots
                </a>
              </li>
              <li>
                Twitter：
                <a
                  href="https://twitter.com/PortalDots"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  @PortalDots
                </a>
              </li>
            </ul>

            <h2>ポリシーの変更</h2>
            <p>
              本ポリシーを変更する場合は、このページを更新し、最終更新日を改めます。
            </p>
          </article>
        </AppContentTopCard>
      </AppContainer>
    </section>
  </main>
</template>

<script>
import AppContainer from '@/components/AppContainer.vue'
import AppSubHeader from '@/components/AppSubHeader.vue'
import AppContentTopCard from '@/components/AppContentTopCard.vue'
import { head } from '~/utils/head'

export default {
  components: {
    AppContainer,
    AppSubHeader,
    AppContentTopCard,
  },
  head() {
    return head(
      'プライバシーポリシー',
      'PortalDots 公式サイトおよびオンラインデモにおけるアクセス解析と情報の取り扱いについて。'
    )
  },
}
</script>

<style lang="scss" scoped>
.privacy {
  &-main {
    margin-top: #{-$spacing-xl * 2};
    padding-bottom: $spacing-xl;

    &__card {
      padding: $spacing-lg $spacing-lg;

      @media screen and (max-width: 640px) {
        padding: $spacing $spacing-md;
      }

      ::v-deep a {
        word-break: normal;
        overflow-wrap: anywhere;
      }
    }

    &__updated {
      color: $color-muted;
      font-size: 0.875rem;
      margin-top: 0;
    }
  }
}
</style>
