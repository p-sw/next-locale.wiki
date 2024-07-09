# 프로젝트 구조

본 문서에서는 패키지의 사용자가 NextJS App Directory 아키텍처를 사용한다고 가정합니다.

```
- Project Root
  ㄴapp
    ㄴlayout, pages...
  ㄴlocales
    ㄴjson
      ㄴ{lang}.json
    ㄴtype.ts
    ㄴcontext.ts
```

또한, 본 문서에서는 사용자의 언어를 감지하고 그에 맞는 {lang}.json을 가져오는 일에 대해 다루지 않습니다.  
이는 추후 다른 분리된 패키지로 만들어져 다뤄질 예정입니다.

따라서, 여기에서는 `getLocale()` 이라는 서버 사이드 함수가 있다고 가정하도록 하겠습니다.


# 1. 타입 만들기

먼저 Locale json의 타입을 만들겠습니다.

`@/locales/type.ts`

```ts
import { MergeLocales } from "@p-sw/next-locale";

export type Locale = MergeLocales<
  Awaited<typeof import('./json/en.json')>,
  Awaited<typeof import('./json/ko.json')>
>;
```

각 언어의 json 파일은 같은 구조 / 키를 가지고 있어야 합니다.
하나라도 키가 다를 경우 이는 타입에 표시되지 않으며, 접근하려고 할 경우 타입스크립트에서 오류가 표시될 수 있습니다.

# 2. Context 만들기

`@/locales/context.ts`

```ts
"use client"

import { createLocaleContext } from "@p-sw/next-locale";
import type { Locale } from "./type";

export const [useLocale, LocaleContext] = createLocaleContext<Locale>()
```

명심해야 할 점은 `createLocaleContext`가 내부적으로 `React.createContext`를 호출하기 때문에, `createLocaleContext` 함수가 쓰이는 파일은 무조건 "use client"가 명시되어 있어야 합니다.

그렇지 않을 경우 NextJS에서 런타임 오류가 발생할 수 있습니다.

# 3. Server Side Component에서의 Context 설치

```tsx
import { LocaleContext } from "@/locales/context.ts"

export default async function ServerSideComponentOrPageOrLayout({ children }: { children: ReactNode } ) {
  const locale = getLocale();
  
  return (
    <LocaleContext value={{ root: locale.root }}>
      {children}
    </LocaleContext>
  );
}
```

# 4. Client Side Component에서의 Context 사용

```tsx
import { useLocale } from "@/locales/context.ts"

export default function ClientSideComponent() {
  const $ = useLocale()

  return <div>{$.root.text}</div>
}