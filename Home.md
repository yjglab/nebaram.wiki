# Nebaram Wiki

![image](https://github.com/yjglab/nebaram/assets/70316567/37a6f010-c733-4825-88f0-f2f3256cbb18)

- 네바람은 개발자로써 전진하는 저의 모습과 강점을 국제적으로 알리고자한 목표로 설립된 웹 사이트입니다.
- 이 문서에서는 네바람을 개발하면서 진행한 이슈 해결 과정과 리팩토링 및 패키지 마이그레이션 과정에 관하여 다룹니다.

---

# 국제화 라이브러리 마이그레이션 [24.01.23 - 24.01.29]

#### 잘 동작하고 있던 ```next-intl```을 왜 ```i18next```로 바꾸었을까?

> Next-intl을 이용한 국제화 라우팅 구현은 초기 기획대로 성공적으로 구현되었습니다. 하지만 개발이 완료된 지난해 9월 부터 패키지 종속성 업데이트를 진행하면서 조금씩 문제점이 발견되기 시작했어요. 대표적으로 고려되는 문제점들은 아래와 같았습니다.

1. page.tsx를 제외한 하위 서버 컴포넌트에서도 Props 없이 현재 페이지의 동적 파라미터에 접근할 수 있는 장점이 있지만 모든 페이지 및 레이아웃 컴포넌트를 정적 렌더링으로 강제하는 메서드의 사용이 필수적임. (이는 Next.js 서버 컴포넌트에서 현재 동적 파라미터에 접근할 수 있는 별도의 메서드를 제공하지 않기 때문)
2. JSON 메시지 파일(다국어 번역 파일)의 데이터 중 어레이 타입의 데이터를 오브젝트 또는 어레이로 파싱하여 불러올 수 있는 기능이 없음. (이로 인해 컴포넌트 내에서 데이터를 개발자가 원하는 타입에 맞게 추가 가공해주어야 하는 번거로움 발생)
3. 사용하지도 않는 루트 페이지와 레이아웃을 강제로 구성해야 하며 루트 페이지 접근 시 Locale 페이지로 항상 수동으로 리디렉션 해주어야 함.
4. 페이지 인터셉트 및 병행 라우팅이 차단(무시)됨. (이 부분은 Next.js 측의 문제입니다)

사이트를 지속적으로 업데이트 해오면서 위 내용들은 꾸준히 인지하고 있었고 오픈소스 토론란도 계속 검토하고 있었습니다. 1의 경우 Next.js 자체의 문제이지만 6개월이 지난 현재, 메이저 버전이 업데이트(13->14)되었음에도 Next.js측의 변화가 이루어지지 않았고 이번 기회에 다른 라이브러리로의 전환을 통해 다른 방식으로 해결하고자 했습니다.

---

#### i18next 라이브러리로의 마이그레이션은 어떻게 진행되었고 어떤 변화가 이루어졌나?

> 1. Depth가 길어지지 않는 선까지만 파라미터를 Props로 보내자.

Next.js는 현재 page.tsx를 제외한 임의의 서버 컴포넌트 위치에서 라우트 파라미터(Locale 등)를 읽을 수 있는 API를 제공하지 않습니다. 이를 위해 Next-intl 측이 시도한 방법은 미들웨어를 사용하여 들어오는 요청에 헤더를 추가해 파라미터를 저장하는 방식을 사용합니다. 하지만 헤더의 사용은 동적 렌더링으로 이어지므로, 서버 컴포넌트에서는 불가능합니다. 그래서 useTranslation 훅을 사용하되, ```unstable_setRequestLocale```라는 메서드를 실행하여 정적 렌더로 강제 변환한 후 다른 서버 컴포넌트에서도 파라미터에 접근할 수 있게 합니다. 

만약 이 방식을 쓰지 않는다면 동적 파라미터를 모든 서버 컴포넌트의 props로 내려주어야 하고 이는 굉장히 불편하다고 말합니다.
이 의견에 동의합니다. 하지만 모든 서버 컴포넌트에 ```unstable_setRequestLocale```를 사용하여 정적 렌더링을 강제하는 것도 시각적으로 편리해보이지는 않았습니다.

```typescript
import {unstable_setRequestLocale} from 'next-intl/server';
 
export default function ServerPage({params: {locale}}) {
  unstable_setRequestLocale(locale); // 정적 렌더링을 강제합니다. 반드시 번역 메서드가 호출되기 전 위치에 있어야 합니다.
  const t = useTranslations('IndexPage');
 
  return (
    // ...
  );
}
```

그래서 이러한 방식을 제거하고 새로운 i18next 환경에선 아래와 같은 방법으로 진행했습니다.
###### [Nebaram 서버 컴포넌트 예시] 하위 컴포넌트에서 사용될 번역 리소스를 미리 변환하여 props로 전달해줍니다. 하위 컴포넌트에서는 전달받은 리소스를 그대로 렌더링만합니다.

```typescript
// ProjectDetailPage.tsx
const ProjectDetailPage: FC<Props> = async ({ params: { lng, projectId } }) => {
  const { t } = await useTranslation(lng, "projects"); // only server-components hooks.
  const project: ProjectDevelopment = t(
    `ProjectSection.projectsDevelopment.${parseInt(projectId) - 1}`,
    {
      returnObjects: true,
    }
  );

  return (
    <main className="min-h-screen mt-14 ...">
      <HeaderSection project={project} lng={lng} />
      ... Other Sections
    </main>
  );
};

const HeaderSection: FC<Props> = ({ project, lng }) => {
  const { t } = useTranslation(lng, "projects"); // 클라이언트측 번역이 필요할 경우

  return (
    // ...project 데이터 렌더링
  );
}
```

###### [Nebaram 클라이언트 컴포넌트 예시] 전달받은 lng 파라미터를 이용해 첫 마운트 시 모든 번역 리소스를 전역 상태로 단 1회만 저장하고 브라우저가 리프레시 되지 않는 동안은 절대로 다시 요청하지 않도록 합니다.
```typescript
// ProjectSection.tsx
"use client"

const ProjectSection: FC<Props> = ({ lng }) => {
  const { t } = useTranslation(lng, "projects"); // only client-components hooks.
  const projects = useAppSelector((state) => state.projects.projects);
  const dispatch = useAppDispatch();

  useEffect(() => {
    if (!projects[0]) {
      dispatch(
        SET_PROJECTS_DATA({
          development: t("ProjectSection.projectsDevelopment", {
            returnObjects: true,
          }),
          // ...
        })
      );
    }
  }, []);

  return (
    <section className="mb-20 min-h-screen ...">
      {projects?.map((project, index) => (
        <ProjectCard
          key={project.title?.[0]}
          lng={lng}
          project={project}
          index={index}
        />
      ))}
    </section>
  );
};
```

##### 다른 방법은 없을까?

이 방법 외에도 서버 상태를 저장해주는 라이브러리(...Tanstack Query, SWR)를 사용해 서버 컴포넌트에서 번역 리소스를 미리 캐싱해두고 하위 서버 컴포넌트에서 접근하는 방법도 가능할 것으로 보입니다. 

---

> 2. i18next의 어레이로 반환해주는 속성을 사용하고 기존에 비효율적으로 구성되었던 코드와 메시지 파일을 전부 제거/구조 변환하여 코드 가독성을 올리자.

next-intl에서는 JSON데이터를 오브젝트나 어레이로 반환해주는 기능이 없습니다. 그래서 일일이 각 key의 문자열 데이터를 불러와 컴포넌트 자체에서 객체 또는 어레이를 구성해줘야하는 번거로움이 있었어요. i18next에서는 오브젝트/어레이 반환 속성이 존재하여 기존 코드 가독성이 크게 증가할 수 있었습니다. 또한 전역 상태로 관리하여 컴포넌트가 마운트될 때마다 번역 메서드를 사용해 로드하던 방식을 단 1회 호출로 변경했습니다. 아래는 Nebaram의 Projects 페이지에서 모든 프로젝트 데이터를 불러와 저장하는 코드입니다.

###### next-intl에서 배열로 구성된 JSON 번역 리소스를 로드했던 방식
```typescript
const t = useTranslations("projects");
const projects: Projects = {
  development: Array.from(
    {
      length: parseInt(t(`ProjectSection.projectsDevelopmentCount`)),
    },
    (_, i) => i
  ).map((id) => ({
    id: id,
    content: {
      category: "development",
      projectCategory: t(
        `ProjectSection.projectsDevelopment.${id}.projectCategory`
      ),
      date: t(`ProjectSection.projectsDevelopment.${id}.date`),
      src: t(`ProjectSection.projectsDevelopment.${id}.thumbnailSrc`),
      title1: t(`ProjectSection.projectsDevelopment.${id}.title1`),
      title2: t(`ProjectSection.projectsDevelopment.${id}.title2`),
      description1: t(`ProjectSection.projectsDevelopment.${id}.description1`),
      description2: t(`ProjectSection.projectsDevelopment.${id}.description2`),
    },
  })),
  design: Array.from( // ...
  ).map((id) => ({ // ...
  })),
  ongoing: Array.from( // ...
  ).map((id) => ({ // ...
    },
  })),
};
```

###### i18next에서 배열로 구성된 JSON 번역 리소스를 로드하는 방식
```typescript
const projects = useAppSelector((state) => state.projects.projects);
const dispatch = useAppDispatch();
const { t } = useTranslation(lng, "projects");

useEffect(() => {
  if (!projects[0]) { // projects 데이터들이 존재하는 한 절대 호출하지 않습니다
    dispatch(
      SET_PROJECTS_DATA({
        development: t("ProjectSection.projectsDevelopment", {
          returnObjects: true,
        }),
        design: t("ProjectSection.projectsDesign", { // ...
        }),
        ongoing: t("ProjectSection.projectsOngoing", { // ...
        }),
      })
    );
  }
}, []);

```

---

> 3. 사용하지 않는 루트 페이지와 루트 레이아웃을 제거하고 미들웨어를 통해 리디렉션.

기존에 [locale]페이지로 수동 리디렉션하고 있었던 RootLayout과 RootPage는 제거되었습니다. 리디렉션은 미들웨어에서 수행합니다. 또한 사용자 브라우저의 쿠키, Accept-Language 헤더를 확인하고 기존 위치의 URL에서 언어 정보를 감지할 수 있는 경우 해당 언어로 리디렉션 하도록 구성했습니다.

```typescript
export function middleware(req: NextRequest) {
  let lng: string | undefined | null;
  // 쿠키에 언어 정보가 있다면 이 언어 정보를 사용
  if (req.cookies.has(cookieName))
    lng = acceptLanguage.get(req.cookies.get(cookieName)?.value);
  if (!lng) {
  // Accept-Language 헤더에 등록된 언어 정보 사용
    lng = acceptLanguage.get(req.headers.get("Accept-Language"));
  }
  // 정보가 없는 경우 디폴트 언어 사용
  if (!lng) {
    lng = fallbackLng;
  }
  // 요청 URL이 지원되지 않는 언어인 경우 디폴트 언어로 리디렉션 (현재 ko, en)
  if (
    !languages.some((loc) => req.nextUrl.pathname.startsWith(`/${loc}`)) &&
    !req.nextUrl.pathname.startsWith("/_next")
  ) {
    return NextResponse.redirect(
      new URL(`/${lng}${req.nextUrl.pathname}`, req.url)
    );
  }
  // referer 헤더를 통한 언어 감지가 되는 경우 (이전 위치의 경로 locale 확인)
  if (req.headers.has("referer")) {
    const refererUrl = new URL(req.headers.get("referer") || "");
    const lngInReferer = languages.find((l) =>
      refererUrl.pathname.startsWith(`/${l}`)
    );
    const response = NextResponse.next();
    if (lngInReferer) {
      response.cookies.set(cookieName, lngInReferer);
    }
    return response;
  }
  return NextResponse.next();
}
```

---

> 4. 국제화 라우팅에서 페이지 인터셉트가 차단되는 문제는 Next.js측의 문제이며, 아직 해결되지 않았습니다.

프로덕션 배포시 현재 i18n이 활성화된 페이지의 경우 페이지 인터셉트가 무시되는 문제가 있습니다. 이 부분은 처음 알게된 내용이며 Vercel은 이 부분에 대해 버그가 아니며 아직 해결책이 없다고 말합니다. 우선은 조금 기다려야 할 것 같습니다.

---

#### 결론

이번 리팩터링을 통해 사용하지 않는 클라이언트 컴포넌트를 대거 제거하고 코드 수를 크게 줄일 수 있었습니다. 또한 약간의 렌더링 성능 향상을 이루게 되어 기쁩니다. 개인적인 불편함으로 인해 마이그레이션을 진행하게 되었지만, 국제화 라우팅을 가볍고 빠르게 구현할 수 있는 환경을 제공해주신 ```next-intl```측에 감사드립니다. 

![image](https://github.com/yjglab/nebaram/assets/70316567/c80353a4-869b-4e95-9523-33ed763c07f7)
