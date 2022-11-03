[DndContext](https://docs.dndkit.com/api-documentation/context-provider)

- dnd kit에서 제공하는 훅과 구성요소를 사용하기 위한 Context provider.

[Droppable](https://docs.dndkit.com/api-documentation/droppable)

- useDroppable을 사용해 draggable을 드래그해서 놓을 컴포넌트를 생성할 수 있다. 고유의 id가 필요함.

[Draggable](https://docs.dndkit.com/api-documentation/draggable)

- useDraggable을 사용해 드래그할 컴포넌트를 생성할 수 있다. 고유의 id가 필요함.

[Sortable Context](https://docs.dndkit.com/presets/sortable/sortable-context)
- useSortable을 사용해 SortableContext 내에서 정렬되고 서로 swap할 수 있는 컴포넌트를 생성할 수 있다. 고유 id 필요함
- SortableContext에는 Sortable들의 고유 id에 대한 배열 items, 어떤 방식으로 정렬하고 순서를 바꿀 것인지에 대한 strategy를 지정해야함.
- 배열 형식으로 만들기 위해서는 CSS의 grid 속성을 활용한다. grid를 만들고, 각 Sortable에 관련 속성을 지정해 크기 조정, 위치 조정 등을 할 수 있음.


테스트 한 것
- 테스트 레포지토리 생성 [링크](https://github.com/jyhyun97/dndkit_test)
- draggable, droppable 훅 사용
- DndContext의 Props, 이벤트리스너 사용
- droppable로 그리드 생성
- draggable을 droppable에 옮기기
- sortable 사용 및 여러 줄 그리드로 만들기
- grid 관련 스타일을 지정해 크기 조절하기

메모

api에 적어도 고유의 id, x, y 좌표, w, h 크기는 필요할 듯

grid layout보다 직접 구현해야 하는 부분이 많을 듯(사이즈 조절, 그리드 내 자유 배치(투명한 더미를 사용?) 등)


https://user-images.githubusercontent.com/72776427/199656026-41b659c1-0ef6-4e29-afdf-7c4ba11b5059.mov

