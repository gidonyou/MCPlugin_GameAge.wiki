# \[맵 설정]

본 플러그인은 모든 맵과 호환이 가능하지만 상자가 스폰되는 과정에 플레이어가 갈수 없는 공간에 상자가 스폰될수가 있습니다.

따라서 블럭이 소환을 막는 방법이 몇가지 있는데:
- 소환되면 안되는 구간에 STONE_SLAB2를 설치한다.
- 게임 설정 (config.yml) 에서 최소 Y (MINY) 와 최대 Y (MAXY) 를 수정한다.
- 게임 설정 (config.yml) 에서 게임 플레이 범위 (MAP_LENGTH) 를 수정한다.

따라서 ‘GameAge/ItemDistribute.java’ 를 확인해 보시면 몇가지 블랙 리스트를 추가를 했는데, 상자가 소환 될려면 아래에 있는 모든 조건을 다 통과해야합니다.

- 소환된 상자 리스트가 비어있다
- 설치할 위치에 있는 블럭이 AIR (공기) 가 아니다
- 소환될 위치 밑에 (y-1) 블럭이 아래있는 블럭들이 아니다
  - AIR
  - GLOWSTONE
  - STONE_SLAB2
  - TORCH
  - REDSTONE_BLOCK
  - STONE_PLATE
  - COMMAND
  - COMMAND_CHAIN
  - COMMAND_REPEATING
  - 지금까지 스폰이된 SHULKERBOX
-소환될 위치부터 1-7 블럭 중 AIR가 아닌 블럭이 있다.
-소환될 위치부터 1-7 블럭 중 STONE이나 STONE_SLAB2가 없다.

이 조건을 수정하고 싶으시다면 소스파일을 다운(포크/FORK) 받아 수정하셔야 합니다. 수정후에 수정하신 소스를 저한테 다시 보내주시면 (PULL REQUEST) 하면 고려한후 많이 쓰일것 같으면 원래 코드에 적용을 하겠습니다.
