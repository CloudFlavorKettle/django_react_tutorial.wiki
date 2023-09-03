시작부터 불상사가 있었다. read.me 파일을 실수로 생성해버리는 바람에 커밋이 이상하게 되었던것.

브런치가 나뉘어서 merge를 해야하는데 하지 못했다. there isn’t anything to compare라고 오류가 생겼기 때문이다.

`git pull origin main --allow-unrelated-histories`

결국 위의 명령어로 read.me를 pull 해서 가져온 뒤에 다시 커밋을 하는 것으로 merge가 가능하게 되었다.