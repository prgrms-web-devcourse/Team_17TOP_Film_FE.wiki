## 만나게 된 문제

스토리북을 사용하면서 warning이 뜨는것을 보게 되었다.

이유는 바로 defaultValue가 storybook^7에서는 사라질것이고, 현재 deprecated되었다는것이다.

따라서 ^7버전에서는 어떻게 사용되는지 깃헙에 들어가보았다.

## 깃헙 파헤치기

기존에 설정되지 않은 args의 경우 컴포넌트의 prop types로 추론할 수 있다면 argTypes.defaultValue로 설정하였다.

하지만 6.3버전부터 더이상  default value를 추론하지 않으며 arg를 undefined로 설정한다고한다.

따라서 프레임워크에서 설정한 Default value를 따를 수 있도록 한다고 한다!

### 참고
[storybook migration문서](https://github.com/storybookjs/storybook/blob/next/MIGRATION.md)