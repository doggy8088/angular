<docs-decorative-header title="安裝" imgSrc="adev/src/assets/images/what_is_angular.svg"> <!-- markdownlint-disable-line -->
</docs-decorative-header>

透過線上入門範本快速上手 Angular，或在本機用終端機開始。

## 線上遊玩

如果你只想在瀏覽器裡玩玩 Angular，不想建立專案，可以使用我們的線上沙箱：

<docs-card title="Playground" href="/playground" link="在 Playground 中開啟" iconImgSrc="adev/src/assets/icons/playground.svg" titleInline>
玩 Angular 應用程式最快的方式，完全不需要任何設定。
</docs-card>

## 在本機建立新專案

如果你要開始一個新專案，通常會想建立本機專案，這樣才能使用 Git 之類的工具。

### 前置需求

- **Node.js**：[v22.22.3 或更新版本](/reference/versions)
- **文字編輯器**：我們推薦 [Visual Studio Code](https://code.visualstudio.com/)
- **終端機**：執行 [Angular CLI](/tools/cli) 指令時需要
- **開發工具**：為了改善你的開發流程，我們推薦 [Angular Language Service](/tools/language-service)

### 操作說明

以下指南會帶你一步步建立本機 Angular 專案。

#### 安裝 Angular CLI

開啟終端機（如果你使用 [Visual Studio Code](https://code.visualstudio.com/)，可以開啟[整合式終端機](https://code.visualstudio.com/docs/editor/integrated-terminal)），然後執行下列指令：

<docs-code-multifile>
  <docs-code
    header="npm"
    language="shell"
    >
    npm install -g @angular/cli
    </docs-code>
  <docs-code
    header="pnpm"
    language="shell"
    >
    pnpm install -g @angular/cli
    </docs-code>
  <docs-code
    header="yarn"
    language="shell"
    >
    yarn global add @angular/cli
    </docs-code>
  <docs-code
    header="bun"
    language="shell"
    >
    bun install -g @angular/cli
    </docs-code>
</docs-code-multifile>

如果你在 Windows 或 Unix 上執行這個指令時遇到問題，請查看 [CLI 文件](/tools/cli/setup-local#install-the-angular-cli)了解更多資訊。

#### 建立新專案

在你的終端機中，執行 CLI 指令 [`ng new`](cli/new)，並加上想要的專案名稱。在以下範例中，我們使用的範例專案名稱是 `my-first-angular-app`。

```shell
ng new <project-name>
```

如果你不想全域安裝 Angular CLI，可以跳過上一步，改用你的套件管理員建立專案。這會替你執行 `ng new`，並支援它所有的選項：

<docs-code-multifile>
  <docs-code
    header="npm"
    language="shell"
    >
    npm init @angular@latest <project-name>
    </docs-code>
  <docs-code
    header="pnpm"
    language="shell"
    >
    pnpm create @angular <project-name>
    </docs-code>
  <docs-code
    header="yarn"
    language="shell"
    >
    yarn create @angular <project-name>
    </docs-code>
  <docs-code
    header="bun"
    language="shell"
    >
    bun create @angular <project-name>
    </docs-code>
</docs-code-multifile>

Angular CLI 會以專案本機相依套件的形式安裝，因此你仍然可以透過套件管理員在專案目錄中執行它的指令，例如 `npx ng generate component`。

畫面會呈現一些專案的設定選項讓你選擇。使用方向鍵與 Enter 鍵來瀏覽並選取你想要的選項。

如果你沒有特別偏好，只要按下 Enter 鍵採用預設選項，即可繼續進行設定。

在你選好設定選項、CLI 完成設定流程後，你應該會看到下列訊息：

```text
✔ Packages installed successfully.
    Successfully initialized git.
```

到了這一步，你的專案已經可以在本機執行了！

#### 在本機執行你的新專案

在終端機中，切換到你的新 Angular 專案。

```shell
cd my-first-angular-app
```

此時你所有的相依套件都應該已安裝完成（你可以檢查專案中是否存在 `node_modules` 資料夾來確認），因此你可以執行下列指令來啟動專案：

```shell
npm start
```

如果一切順利，你應該會在終端機看到類似的確認訊息：

```text
Watch mode enabled. Watching for file changes...
NOTE: Raw file sizes do not reflect development server per-request transformations.
  ➜  Local:   http://localhost:4200/
  ➜  press h + enter to show help
```

現在你可以前往 `Local` 顯示的路徑（例如 `http://localhost:4200`）查看你的應用程式。祝你寫程式愉快！🎉

### 運用 AI 協助開發

想在你偏好的 AI 驅動 IDE 中開始建置，請[查看 Angular 提示詞規則與最佳實務](/ai/develop-with-ai)。

## 下一步

現在你已經建立好 Angular 專案，可以在我們的[精華指南](/essentials)中進一步了解 Angular，或從深入指南裡挑選一個主題！
