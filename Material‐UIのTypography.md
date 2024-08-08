Next.jsでMaterial-UIのTypographyを導入

1. 必要なパッケージのインストール
まず、Material-UIのCoreとIconsパッケージをインストールします。これには、Material-UIの基本的なコンポーネントとアイコンが含まれています。

```
npm install @mui/material @emotion/react @emotion/styled
```
```
yarn add @mui/material @emotion/react @emotion/styled
```

2. _app.tsxでThemeProviderを設定
_app.tsxでThemeProviderを使ってテーマを設定します。これにより、アプリ全体でMaterial-UIのテーマを統一。

```pages/_app.tsx
import { ThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import type { AppProps } from 'next/app';

// テーマのカスタマイズ
const theme = createTheme({
  // ここでテーマをカスタマイズできます
  typography: {
    // 例えば、全体のフォントファミリーを設定することができます
    fontFamily: 'Roboto, Arial, sans-serif',
  },
});

function MyApp({ Component, pageProps }: AppProps) {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <Component {...pageProps} />
    </ThemeProvider>
  );
}

export default MyApp;
```

3. Typographyコンポーネントの使用
Material-UIのTypographyコンポーネントをページやコンポーネント内で使用します。以下はpages/index.tsxの例

```tsx
import { Typography } from '@mui/material';

const HomePage = () => {
  return (
    <div>
      <Typography variant="h1" gutterBottom>
        Welcome to My App
      </Typography>
      <Typography variant="body1">
        This is a sample text using Material-UI's Typography component.
      </Typography>
    </div>
  );
};

export default HomePage;
```
4. CSS Baselineの利用（オプション）
CssBaselineコンポーネントは、デフォルトのブラウザスタイルをリセットし、Material-UIのスタイルを適用するために使います。これは_app.tsxでインポートして使用します（上記の例で示しています）。