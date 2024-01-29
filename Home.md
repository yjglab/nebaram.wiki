# Nebaram Wiki

![image](https://github.com/yjglab/nebaram/assets/70316567/37a6f010-c733-4825-88f0-f2f3256cbb18)

- 네바람은 개발자로써 전진하는 저의 모습과 강점을 국제적으로 알리고자한 목표로 설립된 웹 사이트입니다.
- 이 문서에서는 네바람을 개발하면서 진행한 이슈 해결 과정과 리팩토링 및 패키지 마이그레이션 과정에 관하여 다룹니다.

---

# 국제화 라이브러리 마이그레이션 [24.01.23 - 24.01.29]

### 잘 동작하고 있던 라이브러리 Next-intl을 왜 i18next로 바꾸었을까?

Next-intl을 이용한 국제화 라우팅 구현은 초기 기획대로 성공적으로 구현되었습니다. 하지만 개발이 완료된 지난해 9월 부터 패키지 종속성 업데이트를 진행하면서 조금씩 문제점이 발견되기 시작했어요. 대표적으로 고려되는 문제점들은 아래와 같았습니다.

1. 임의의 서버 컴포넌트에서도 Props 없이 현재 페이지의 locale 파라미터에 접근할 수 있는 장점이 있지만 모든 페이지 및 레이아웃 컴포넌트를 정적 렌더링으로 강제하는 메서드의 사용이 필수적임. (서버 컴포넌트에서의 번역 메서드 사용이 불가피한 이유는 메타데이터와 번역 리소스 프리로드)
2. JSON 메시지 파일(다국어 번역 파일)의 데이터 중 어레이 타입의 데이터를 오브젝트 또는 어레이로 파싱하여 불러올 수 있는 기능이 없음. (이로 인해 컴포넌트 내에서 데이터를 개발자가 원하는 타입에 맞게 추가 가공해주어야 하는 번거로움 발생)
3. 사용하지도 않는 루트 페이지와 레이아웃을 강제로 구성해야 하며 루트 페이지 접근 시 Locale 페이지로 항상 수동으로 리디렉션 해주어야 함.
4. 페이지 인터셉트 및 병행 라우팅이 차단(무시)됨.

사이트를 지속적으로 업데이트 해오면서 위 내용들은 꾸준히 인지하고 있었고 오픈소스 커뮤니티에서도 토론이 계속되고 있었습니다. 1의 경우 Next.js 자체의 문제이지만 6개월이 지난 현재, 메이저 버전이 업데이트(13->14) 되었음에도 개선이 이루어지지 않았고 이번 기회에 다른 라이브러리로의 전환을 통해 일괄 해결하고자 했습니다.

### i18next 라이브러리로의 마이그레이션은 어떻게 진행되었고 어떤 변화가 이루어졌나?

> 임의의 서버 컴포넌트에서도 Props 없이 현재 페이지의 locale 파라미터에 접근할 수 있는 장점이 있지만 모든 페이지 및 레이아웃 컴포넌트를 정적 렌더링으로 강제하는 메서드의 사용이 필수적임.

###### 문제는 아니지만.. 말그대로 불안정해보인다.

24.01.23 기준으로 Next.js는 현재 임의의 서버 컴포넌트 위치에서 라우트 파라미터(Locale 등)를 읽을 수 있는 API를 제공하지 않습니다. 이를 위해 Next-intl이 시도한 방법은 미들웨어를 사용하여 들어오는 요청에 헤더를 추가하여 파라미터를 저장하는 방식을 사용합니다. 하지만 헤더의 사용은 동적 렌더링으로 이어지므로, 서버 컴포넌트에서는 불가능합니다. 그래서 ```unstable_setRequestLocale```라는 메서드를 만들어 정적 렌더링으로 강제 변환한 후 레이아웃과 페이지에서 받은 파라미터에 접근할 수 있게 합니다. 

###### 왜 이런 작업을 해야하는가?

서버 컴포넌트에서 번역 메서드의 사용은 언어별 메타데이터 제공과 리소스 프리로드를 위해 꼭 필요합니다. 또한 Next-intl측에서 말하길, 모든 컴포넌트에서 locale 파라미터에 접근하자고 locale을 전체 컴포넌트의 props로 내려주는 것은 굉장히 불편하다고 말합니다. <br />

이 의견에 동의합니다. 하지만 모든 서버 컴포넌트에 ```unstable_setRequestLocale```를 사용하여 정적 렌더링을 강제하는 것도 시각적으로 편리해보이는 방식은 아니었습니다. 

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

이러한 방식을 제거하고 새로운 i18next 환경에선 아래와 같은 방법으로 진행했습니다.
###### [서버 컴포넌트 예시] 리소스를 미리 번역하여 props로 전달해줍니다. 하위 컴포넌트에서는 전달받은 리소스를 그대로 렌더링합니다.

```typescript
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

###### [클라이언트 컴포넌트 예시] 전달받은 lng 파라미터를 이용해 첫 마운트 시 모든 번역 리소스를 전역 상태로 단 1회만 저장하고 브라우저가 리프레시 되지 않는 동안은 절대로 다시 요청하지 않습니다.
```typescript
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
          design: t("ProjectSection.projectsDesign", {
            returnObjects: true,
          }),
          ongoing: t("ProjectSection.projectsOngoing", {
            returnObjects: true,
          }),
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
이 방법 외에도 서버 상태를 저장해주는 라이브러리(...Tanstack Query, SWR)를 사용해 서버 컴포넌트에서 번역 리소스를 미리 캐싱해두고 하위 서버 컴포넌트에서 접근하는 방법도 가능할 것으로 보입니다.
