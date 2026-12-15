# SEJAKBOX 박스 판 (box-releases)

SEJAKBOX 박스가 스스로 받아 올리는 소프트웨어 묶음을 두는 곳입니다.

- 묶음: `box-<판>.tar.gz` — 태그 `v<판>` 의 Release 에 붙습니다.
- 모든 묶음은 SEJAKBOX 릴리스 키(Ed25519)로 서명되어 있고, 박스는 서명과 sha256 이 맞는 것만 올립니다.
- 이 저장소에는 묶음만 둡니다. 소스는 따로 있습니다.
- Release 는 릴리스 도구(`tools/release.py publish`)가 만듭니다. 손으로 만들거나 고치지 마세요.
