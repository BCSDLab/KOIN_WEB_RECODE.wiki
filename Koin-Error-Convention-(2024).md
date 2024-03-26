# Koin Error Convention


### 검증된 에러 컨벤션이 왜 필요한가

- 현재 [코인](https://koreatech.in) 서버에서 제공하는 에러 객체는 다음과 같습니다.
```ts
error {
   code: 100011,
   message: 'error message'
}
```
- 이러한 에러 객체는 각각의 상태마다 다르게 응답되며, 클라이언트에서는 에러 분기 처리를 위한 추가적인 작업이 필요합니다.
- 정확한 에러 분기 처리를 위해서는 우선 코인 에러인지를 확인하는 로직이 필요합니다.
- 따라서 우리 팀은 코인 에러를 확인하는 유틸 함수를 정의하고, 이를 활용하여 검증된 에러들을 처리하기로 결정했습니다.

### 코인 에러 객체 정의

- APIClient에서 axios 요청 시, 오류가 발생하면 응답과 코인 에러 객체가 함께 있는지 확인하는 로직을 추가합니다.
```ts
private isAxiosErrorWithResponseData(error: AxiosError<KoinError>) {
    const { response } = error;
    return response?.status !== undefined
    && response.data?.code !== undefined
    && response.data.message !== undefined;
  }
```

- 만약 에러가 코인 에러 객체를 포함하고 있다면, 필요한 에러 속성만 재정의하여 변환합니다. 또한 코인 에러임을 명시하는 `koin-error` type을 지정합니다.
- 코인 에러를 포함하지 않는다면, 기존 axios 에러를 `axios-error` type 과 함께 지정합니다.
- 이렇게 정의된 오류 객체들을 처리할 수 있도록, 이를 throw 해줍니다.
```ts
// Convert axios error into KoinError
  private normalizeError(error: AxiosError<KoinError>): KoinError | CustomAxiosError {
    if (this.isAxiosErrorWithResponseData(error)) {
      const koinError = error.response!;
      return {
        type: 'koin-error',
        status: koinError.status,
        code: koinError.data.code,
        message: koinError.data.message,
      };
    }
    return {
      type: 'axios-error',
      ...error,
    };
  }
```

 ### Koin 유틸 함수 정의

- 클라이언트 측에서 코인 에러와 서버 에러를 구별할 수 없기 때문에, 유틸리티 함수 `isKoinError`를 정의하여 이를 확인합니다.
- 에러는 기본적으로 `unknown` 으로 간주되기 때문에, error의 타입을 `KoinError`로 강제하고 type을 검사해줍니다.
- 따라서, type이 `koin-error` 라면 `true`를 아니라면 `false` 를 반환합니다.
```ts
export function isKoinError(error: unknown): error is KoinError {
  try {
    //코인 서버 에러인지 아닌지를 확인
    return (error as KoinError).type === 'koin-error';
  } catch {
    return false;
  }
}
```

### Usage Example
- 클라이언트쪽으로 throw 된 에러는 다음과 같은 형태가 될 것 입니다. 
<img width="593" alt="image" src="https://github.com/BCSDLab/KOIN_WEB_RECODE/assets/101982606/e43226e0-51da-45f9-9aef-7f630c8e3cb3">


- 이렇게 검증된 에러의 사용 예시는 다음과 같습니다.
- 아직 에러 코드가 number 형태로 제공되어 구분이 불분명하기 때문에, 일단은 status를 기준으로 에러 분기 처리를 진행했습니다.
- 일반적으로 스웨거에 명시된 에러 코드들을 모두 처리하는것을 권장드립니다. 

```ts
const useLogin = (state: IsAutoLogin) => {
...
    onError: (error) => {
      if (isKoinError(error)) {
        if (error.status === 401) showToast('error', error.message || '로그인 인증에 실패했습니다.');
        if (error.status === 403) showToast('error', error.message || '인증되지 않은 이메일입니다.');
        if (error.status === 422) showToast('error', error.message || '로그인 조건이 다릅니다.');
      }
      //
      showToast('error', error.message || '서버 에러가 발생했습니다.');
    },
  });
```

