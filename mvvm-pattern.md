- **패턴**: MVVM (Model-View-ViewModel)

- **MVVM 동작 흐름**
1. **View**는 사용자 입력을 **ViewModel**에 전달
2. **ViewModel**은 입력을 처리하고 필요한 데이터를 **Model**에서 가져옴
3. **Model**은 데이터를 반환 → **ViewModel**이 이를 가공
4. **ViewModel**은 **LiveData/StateFlow**를 통해 View에 업데이트
5. **View**는 ViewModel이 전달한 데이터를 바탕으로 UI를 갱신