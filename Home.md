# chaosblade代码结构分析
### 整体代码结构
##### 上层根命令及子命令
##### 注册二级子命令（读取yaml文件，获取命令结构，调用exe下executor.go生成对应场景执行器）
##### 各场景各自为一个代码库
##### 在执行器中或者代码库中加载动作

##### 再下一层为启动实验或停止实验的执行文件（cplus中是应用程序）
##### 底层为具体实验逻辑（cplu中利用gdb调试，进行实验故障注入）
### 代码结构简单分析
##### 利用cobra组成根命令和子命令[Cli命令结构](https://github.com/chaosblade-io/chaosblade/blob/master/cli)
```
func CmdInit() *baseCommand {
	cli := NewCli()
	baseCmd := &baseCommand{
		command: cli.rootCmd,
	}

	....
	// add create command
	createCommand := &CreateCommand{}
	baseCmd.AddCommand(createCommand)

	// add destroy command
	destroyCommand := &DestroyCommand{}
	baseCmd.AddCommand(destroyCommand)
	...

	return baseCmd
}
```
##### 在子命令create中通过注册构成二级子命令[代码地址](https://github.com/chaosblade-io/chaosblade/blob/master/cli/cmd/exp.go)
```
func newBaseExpCommandService(actionService actionCommandService) *baseExpCommandService {
	service := &baseExpCommandService{
		commands:           make(map[string]*modelCommand, 0),
		executors:          make(map[string]spec.Executor, 0),
		bindFlagsFunc:      actionService.bindFlagsFunction(),
		actionRunEFunc:     actionService.actionRunEFunc,
		actionPostRunEFunc: actionService.actionPostRunEFunc,
	}
	service.registerSubCommands() //注册各场景
	for _, command := range service.commands {
		actionService.CobraCmd().AddCommand(command.CobraCmd())
	}
	return service
}
```
```
func (ec *baseExpCommandService) registerSubCommands() {
	// register os type command
	ec.registerOsExpCommands()
	// register jvm framework commands
	ec.registerJvmExpCommands()
	// register cplus
	ec.registerCplusExpCommands()
	// register docker command
	ec.registerDockerExpCommands()
	// register k8s command
	ec.registerK8sExpCommands()
}
```
##### 各场景注册的实现（以Cplus为例）
```
// registerCplusExpCommands
func (ec *baseExpCommandService) registerCplusExpCommands() []*modelCommand {
	file := path.Join(util.GetBinPath(), "chaosblade-cplus-spec.yaml") //获取yaml文件
	models, err := util.ParseSpecsToModel(file, cplus.NewExecutor()) //根据yaml生成model，cpuls.NewExecutor生成cplus对应的执行器，各个场景的执行器[地址](https://github.com/chaosblade-io/chaosblade/tree/master/exec)，添加场景时编写对应执行器代码
	if err != nil {
		return nil
	}
	cplusCommands := make([]*modelCommand, 0) 
	for idx := range models.Models { //循环注册cplus下所有场景（cpuls只有一个场景，os有多个场景）
		model := &models.Models[idx]
		command := ec.registerExpCommand(model, "") //循环注册场景下所有命令
		cplusCommands = append(cplusCommands, command)
	}
	return cplusCommands
}

```
#### [ParseSpecsToModel](https://github.com/chaosblade-io/chaosblade-spec-go/blob/master/util/spec.go)
```
func ParseSpecsToModel(file string, executor spec.Executor) (*spec.Models, error) {
	bytes, err := ioutil.ReadFile(file)
	if err != nil {
		return nil, err
	}
	models := &spec.Models{}
	err = yaml.Unmarshal(bytes, models)
	if err != nil {
		return nil, err
	}
	for idx := range models.Models {
		models.Models[idx].ExpExecutor = executor
	}
	return models, nil
}
```
#### [Model](https://github.com/chaosblade-io/chaosblade-spec-go/blob/master/spec/model.go)
```
type Models struct {
	Version string            `yaml:"version"`
	Kind    string            `yaml:"kind"`
	Models  []ExpCommandModel `yaml:"items"`
}
type ExpCommandModel struct {
	ExpName         string          `yaml:"target"`
	ExpShortDesc    string          `yaml:"shortDesc"`
	ExpLongDesc     string          `yaml:"longDesc"`
	ExpExample      string          `yaml:"example"`
	ExpActions      []ActionModel   `yaml:"actions"`
	ExpExecutor     Executor        `yaml:"-"`
	ExpFlags        []ExpFlag       `yaml:"flags,omitempty"`
	ExpScope        string          `yaml:"scope"`
	ExpPrepareModel ExpPrepareModel `yaml:"prepare,omitempty"`
	ExpSubTargets   []string        `yaml:"subTargets,flow,omitempty"`
}
```
#### yaml文件结构（[以Cplus为例](https://github.com/chaosblade-io/chaosblade-exec-cplus/blob/master/src/main/resources/chaosblade-cplus-spec.yaml)）
```
kind: plugin
version: v1
items:
- target: cplus //二级子命令 blade create cplus ..........
  shortDesc: c++ experiment
  longDesc: c++ experiment for testing program delay, variable changed and method return.
  example: cplus delay --delayDuration 5 --breakLine tcp_server.cpp:39 --fileLocateAndName /home/admin/socketServer/main --forkMode child --processName main --delayDuration 5 --initParams 9527 --libLoad /home/lib
  actions:
  - action: delay //命令执行动作 blade create cplus delay .........
    aliases: []
    flags: //命令参数 
    - desc: delay time
      name: delayDuration
      noArgs: false
      required: true
    longDesc: delay time...
    matchers://命令匹配规则
    - desc: Injection line in source code
      name: breakLine
      noArgs: false
      required: true
    ....
    shortDesc: delay time

...
```
#### 执行器实现如下接口
```
func (e *Executor) Exec(uid string, ctx context.Context, model *spec.ExpModel) *spec.Response {
    ...
    // 在函数中利用spec.IsDestroy(ctx)判断启动实验或销毁实验，例如
    if _, ok := spec.IsDestroy(ctx); ok {
	//调用停止实验函数，向可执行文件或url发送参数和停止命令
    } else {
        //启动实验实验函数，向可执行文件或url发送参数和启动命令
    }
}
```
cpuls为例
```
func (e *Executor) Exec(uid string, ctx context.Context, model *spec.ExpModel) *spec.Response {
	...
	if _, ok := spec.IsDestroy(ctx); ok {
		url = e.destroyUrl(port, uid)
	} else {
		url = e.createUrl(port, uid, model)
	}
	result, err, code := util.Curl(url)
	....
}
```
os为例
```
func (e *Executor) Exec(uid string, ctx context.Context, model *spec.ExpModel) *spec.Response {
	key := model.Target + model.ActionName
	executor := e.executors[key]
	...
	return executor.Exec(uid, ctx, model) // 返回子场景执行器
}
```
os下disk场景diskburn命令执行器
```
func (be *BurnIOExecutor) Exec(uid string, ctx context.Context, model *spec.ExpModel) *spec.Response {
	...
	if _, ok := spec.IsDestroy(ctx); ok {
		readExists := model.ActionFlags["read"] == "true"
		writeExists := model.ActionFlags["write"] == "true"
		// set readExists and writeExists to true if does not specify read and write flags
		if !(readExists || writeExists) {
			readExists = true
			writeExists = true
		}
		return be.stop(ctx, readExists, writeExists, directory)
	}
	if !util.IsDir(directory) {
		return spec.ReturnFail(spec.Code[spec.IllegalParameters],
			fmt.Sprintf("the %s path must be directory", directory))
	}
	....
	return be.start(ctx, readExists, writeExists, directory, size)
}
```
### 各场景具体实现
#### cplus