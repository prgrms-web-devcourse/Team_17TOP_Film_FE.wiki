# 시행착오

select컴포넌트를 만들어야겠다고 마음먹은 후에 어떻게 만들어야 될지 많은 삽질을 하였다.

하지만 가장 중요하게 생각했던 부분은 `보이스오버가 잘 되는지`, `시맨틱한 마크업` 을 신경쓰는것이었다.

하지만 어디서부터 시작해야할지 감도 잡히지 않았고, 계속 만들고 갈아엎기의 연속이었다.

왜 계속 갈아엎게 되나 생각을 하다보니 bottom-up 방식으로 만들다 보니 정작 내가 사용을 할 때 불편한 부분들이 보였기 때문이라는 생각을 했다. 

따라서 어떻게 내가 이 컴포넌트를 사용하고 싶은지부터 생각해보고, 그려보기로 했다.

# top-down으로 생각해보기

그래서 아래와 같은 결과물이 나왔다.

```tsx
<SelectBox 
		options={['test1', 'test2']}
    selectedOption={selecteOption}
		setSelectedOption={setSelecteOption}
    width={250}
/>
```

어떤 Option이 선택되었는지 상위 컴포넌트에서 알아야 하기 때문에 위와같이 `selectedOption`과 `setSelectedOption`을 넘겨주었다.

index.tsx

```tsx
<Label width={width}>
      <Select value={selectedOption}>
        {options.map((option) => (
          <option key={option} value={option}>
            {option}
          </option>
        ))}
      </Select>
    </Label>
```

style.ts

```tsx
const Label = styled.label<{ width: number | string }>`
  position: relative;
  display: inline-block;
  width: ${({ width }) => (typeof width === 'string' ? width : `${width}px`)};

  &::after {
    content: '';
    display: inline-block;
    position: absolute;
    right: 32px;
    top: 45%;
    border: solid 10px transparent;
    border-top-color: rgb(0, 0, 0);
    border-radius: 0.125rem;
    cursor: pointer;
  }
`;

const Select = styled.select`
  padding: 16px 32px;
  width: 100%;
  outline: none;
  border-radius: 4px;

  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
`;
```

이렇게 한다면 아래와 같은 화면을 만나게 된다.

<img src ="https://user-images.githubusercontent.com/70435257/147753798-427ca0ab-6b24-4fe8-b9a8-f1fc94ea9acb.png" />

[참고]

커스텀 화살표를 만들게 하기 위해서는 기본으로 화살표를 제거해야한다.

그 다음 label의 ::after 요소를 통해 화살표를 만들어 준다.

```css
appearance: none
-webkit-appearance: none; //(사파리, 크롬)
-moz-appearance: none; //(파이어폭스) 
```

# useSelect 훅 만들기

selectBox를 눌렀다면 selectBox가 열리고, 그 외에 다른곳을 눌렀다면 selectBox가 닫히는 함수가 필요하다.

다른곳을 눌렀을 떄 selectBox가 닫히는 훅은 document에 이벤트를 설정해야 한다. 따라서 컴포넌트가 렌더링이 될 때 이벤트를 등록해주고, 사라질 때 이벤트를 해제해줘야한다.

또한 selectbox가 클릭이 되었는지, 닫혀있는지 컴포넌트에서 알아야하기 때문에 return값으로 그 상태를 넘겨 주었다.

useSelect.ts

```tsx
const useSelect = <T extends HTMLElement>(
  selectBox: RefObject<T>,
): [boolean, Dispatch<SetStateAction<boolean>>] => {
  const [clickSelectedBox, setClickSelectedBox] = useState(false);

  useEffect(() => {
    const handleSelect = (e: MouseEvent) => {
      if (!e.target) return;

      if (!selectBox.current?.contains(e.target as HTMLElement)) {
        setClickSelectedBox(false);
      }
    };
    document.addEventListener('click', handleSelect);
    return () => document.removeEventListener('click', handleSelect);
  }, [selectBox]);
  return [clickSelectedBox, setClickSelectedBox];
};
```

훅을 적용시켜준 다음 label에 clickEvent를 달아준다. 

다음으로 selectBox의 Option이 나오는 것이 아닌 우리가 만든 option들이 나와야하기 때문에 `preventDefault`속성을 통해  이를 방지한다.

# 기본 동작 막기

index.tsx

```tsx
const SelectBox = ({ options, selectedOption, setSelectedOption, width }: Props) => {
  const labelRef = useRef<HTMLLabelElement>(null);
  const [clickSelectedBox, setClickSelectedBox] = useSelect(labelRef);

  useEffect(() => {
    console.log(clickSelectedBox);
  }, [clickSelectedBox]);

  const handleOpenSelectBox = (e: MouseEvent) => {
    e.preventDefault();
    setClickSelectedBox(true);
  };
  const handleSelectBox = (e: any) => {
    setSelectedOption(e.target.value);
    setClickSelectedBox(false);
  };

  return (
    <Label width={width} ref={labelRef} onMouseDown={handleOpenSelectBox}>
      <Select value={selectedOption} onChange={handleSelectBox}>
        {options.map((option) => (
          <option key={option} value={option}>
            {option}
          </option>
        ))}
      </Select>
      {clickSelectedBox && (
        <SelectItemWrapper>
          {options.map((option) => (
            <SelectItem key={option}>{option}</SelectItem>
          ))}
        </SelectItemWrapper>
      )}
    </Label>
  );
};
```

# 시멘틱한 마크업 신경쓰기

마지막으로 시멘틱한 마크업을 신경써주면 된다.

aria-label은 화면에 현재 요소를 설명할 텍스트가 없을 경우에 사용하는 설명용 텍스트를 담고 있다.

라벨은 사용자 인터페이스의 설명하는 역할을 해야한다.

또한 selectBox가 group 임을 알려줌과 동시에 어떤 그룹인지 알려주면 된다.

```css
import { Dispatch, KeyboardEvent, MouseEvent, SetStateAction, useRef } from 'react';
import { Select, Label, SelectItemWrapper, SelectItem } from './style';
import useSelect from './useSelect';

interface Props {
  options: string[];
  selectedOption: string;
  setSelectedOption: Dispatch<SetStateAction<string>>;
  width: string | number;
  maxHeight: number;
  name: string;
  handleSelectOptionClick: any;
  [x: string]: any;
}

const SelectBox = ({
  options,
  selectedOption,
  setSelectedOption,
  width,
  maxHeight,
  name,
  handleSelectOptionClick,
  ...props
}: Props) => {
  const labelRef = useRef<HTMLLabelElement>(null);
  const [clickSelectedBox, setClickSelectedBox] = useSelect(labelRef);

  const handleOpenSelectBox = (e: MouseEvent) => {
    e.preventDefault();
    setClickSelectedBox(true);
  };

  const handleKeyDown = (e: KeyboardEvent) => {
    if (!e.code) return;
    if (e.code === 'Enter' || e.code === 'Space') {
      setClickSelectedBox(true);
    }
  };

  const handleSelectBox = (e: any, option?: string) => {
    const optionValue = option ? option : e.target.value;
    setSelectedOption(optionValue);

    setClickSelectedBox(false);
    handleSelectOptionClick(optionValue);
  };

  return (
    <Label
      {...props}
      tabIndex={0}
      role="group"
      aria-label={name}
      width={width}
      ref={labelRef}
      onKeyDown={handleKeyDown}
      onMouseDown={handleOpenSelectBox}
    >
      <Select value={selectedOption} onChange={handleSelectBox}>
        {options.map((option) => (
          <option key={option} value={option}>
            {option}
          </option>
        ))}
      </Select>
      {clickSelectedBox && (
        <SelectItemWrapper maxHeight={maxHeight}>
          {options.map((option) => (
            <SelectItem
              key={option}
              onClick={(e) => handleSelectBox(e, option)}
              isSelected={option === selectedOption}
            >
              {option}
            </SelectItem>
          ))}
        </SelectItemWrapper>
      )}
    </Label>
  );
};
export default SelectBox;
```

## 회고

base단위의 작은 컴포넌트를 만들때 어떠한 것들을 신경써야되는지 감이 잘 오지 않을떄가 많은것 같다.

나 또한 이 부분 때문에 수없이 만들었다 지웠다를 반복했다.

이러한 경우에 내가 어떻게 이 컴포넌트를 사용하고 싶은지 생각을 먼저하고 그려본다면 내부의 base컴포넌트 구조가 더 쉽게 잡히는것 같다.

또한 기존의 select 마크업은 스타일적인 변형이 어렵기 때문에 custom컴포넌트를 만들기로 마음을 먹었는데, 시멘틱하게 만들고 싶었다.

많은 것들을 하나의 컴포넌트에 녹아내려다보니 어디서부터 만들어야할지 감이 잘 오지 않았다. 

그래서 천천히 우선순위를 생각하고, 그 과정을 글로 적으면서 해보니 조금은 멀리서 보게 되는것 같아 과정이 잘 보였던것 같다.
