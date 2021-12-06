### typescript로 세팅을 했기 때문에 theme도 type을 각각 지정해줘야했다...
키워드는 declare, type을 새로 만들어서 as const 로 readonly로 만들기
```js
import fonts from './fonts';
import colors from './colors';

export type ITheme = typeof theme;

declare module '@emotion/react' {
  export interface Theme extends ITheme {}
}

export const theme = {
  fonts,
  colors,
} as const;

```