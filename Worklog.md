react 반영과정
react, react-dom local 설치

babel-cli  local 설치
바벨 설치는 끝. babelrc configuration 설치 필요

babel-preset-react babel-preset-env 설치
webpack 설치

# .babelrc

{
    "presets": ["es2015"]
}

# webpack.config.js

module.exports = {
    // 가장 처음 읽을 스크립트파일
    // 여기서부터 import 되어있는 다른 스크립트를 불러온다.
    entry: './src/index.js',

    // 파일을 합치고 ./public/bundle.js 에 저장한다.
    output: {
        path: __dirname + '/public',
        filename: 'bundle.js'
    },

    // ES6 문법과 JSX 문법을 사용한다
    module: {
        loaders: [
            {
                test: /\.js$/,
                loader: 'babel',
                exclude: /node_modules/,
                query: {
                    cacheDirectory: true,
                    presets: ['es2015', 'react']
                }
            }
        ]
    }
};


* 바벨로 server쪽 스크립트도 ES6에서 컴파일 할 수 있군. 근데 이쪽은 node가 해줄텐데 못해주나? 그래서 babel-node 플러그인이 필요한건가?

webpack build가 안되서 babel-cli을 global 설치
babel-preset-es2015는 local 설치

바벨-jsx 플러그인 npm install --save-dev babel-plugin-transform-react-jsx
여기까지 babel jsx 컴파일 성공

babel-preset-react local 설치

.babelrc에서 plugin 제거하니까 bundling 성공함. 이제 이걸로 material-ui 작업해보자

react-hot-loader를 통해서 변경된 component만 불러올 수 있게 나중에 해보자.


여기서부터 material-ui 셋업과정

roboto font install - 모르겠다

babel stage-1 preset이 필요하다고 해서 로컬 설치
material-ui 설치


