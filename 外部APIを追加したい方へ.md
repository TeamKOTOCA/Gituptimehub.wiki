# 外部StatusAPIへの問い合わせ
/scripts/checks/modules/extra/extra.jsがファイルごとへの割り振りを行っています。
ファイルの戦闘にある、PROVIDERSリストに名前と宛先ファイルを追記します。
atlassian社のStatusPageを使っている会社は処理が共通なためファイルは同一にしてあります。

```javascript
export const PROVIDERS = {
    github: async () => import("./extras/atlassian.js"),
    render: async () => import("./extras/atlassian.js"),
    cloudflare: async () => import("./extras/atlassian.js"),
    dropbox: async () => import("./extras/atlassian.js"),
    notion: async () => import("./extras/atlassian.js"),
    openai: async () => import("./extras/atlassian.js"),
    discord: async () => import("./extras/atlassian.js"),
    x: async () => import("./extras/x.js"),
};
```

宛先のファイルは/scripts/checks/modules/extra/extras以下に作り、asyncでgetStatus関数を作成し、
```javascript
export async function getStatus(serviceName, provider) {
    try {
        if (!serviceName || !provider) return null;

        /* 各自の処理 */

        let normalizedStatus = "unknown";
        /* normalizedStatusを実際のステータスに置き換える */
        return {
            name: サービス名,
            normalizedStatus
        };
    } catch (err) {
        return null;
    }
}
```
ステータスはoperational/degaded/downの三段階になるようにswitch文を書き直してください。
エラーが起きたときはnullを返却してください。