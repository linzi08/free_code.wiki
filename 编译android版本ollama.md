```
GOOS=android
GOARCH=arm64
CGO_ENABLED=1

TOOLCHAIN=/android-ndk-r28/toolchains/llvm/prebuilt/linux-x86_64
TARGET=aarch64-linux-android
API=34

CC=$TOOLCHAIN/bin/$TARGET$API-clang
CXX=$TOOLCHAIN/bin/$TARGET$API-clang++
AR=$TOOLCHAIN/bin/llvm-ar
LD=$TOOLCHAIN/aarch64-linux-android/bin/ld
GO111MODULE=on

CGO_CFLAGS="-I$TOOLCHAIN/sysroot/usr/include -static -D__ANDROID__ -D__clang__"

CGO_CXXFLAGS="-static -std=c++17 -stdlib=libc++"
CGO_LDFLAGS="-L$TOOLCHAIN/sysroot/usr/lib/aarch64-linux-android/$API -ldl"

echo "
// +build android

package main
" > platform_android.go

go generate ./...
go build -mod=mod -x -a -v -tags="android cgo" -ldflags="-s -w" -o ollama-android
```