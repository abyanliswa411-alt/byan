name: Cap tools
on:
  workflow_dispatch:
  push:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.14.3
      - run: unzip -o editor.zip
      - run: gradle -p editor assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: EditorSaya-apk
          path: editor/app/build/outputs/apk/debug/app-debug.apk
