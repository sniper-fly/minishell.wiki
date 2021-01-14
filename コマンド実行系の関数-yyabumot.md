複数コマンドの処理をする関数&パイプ処理関数の修正(1/14作成)
```c
// コマンドのリスト(A | B | C のときC->B->A)
typedef struct cmd_lst{
	char **arg;
	struct cmd_lst *next;
}	cmd_lst;

// コマンドのリストのリスト(A ; B ; CのときA->B->C)
typedef struct prcss_lst{
	cmd_lst *c_lst;
	struct prcss_lst *next;
}	prcss_lst;

// パイプ処理をする関数
void exec_pipe(cmd_lst *lst)
{
	int pid;
	int fds[2];
	int status;

void exec_pipe(cmd_lst *lst)
{
	int pid;
	int fds[2];
	int status;


	// この条件式によってパイプが最後かどうか判定&単独のコマンドの場合このifに引っかかってプロセスが終了される
	if(!(lst->next)){
		execvp(lst->arg[0], lst->arg);
		exit(0);
	}

	pipe(fds);
	if((pid = fork())){
		// parent
		close(fds[1]);
		dup2(fds[0], 0);
		close(fds[0]);
		execvp(lst->arg[0], lst->arg);
		wait(&status);
		exit(0);
	}else{
		// child
		close(fds[0]);
		dup2(fds[1], 1);
		close(fds[1]);
		exec_pipe(lst->next);
		exit(0);
	}
}

// コマンドのリストのリストをwhileで回してすべてのコマンドを実行する
void exec_cmd(prcss_lst *p_lst)
{
	int child;
	int status;

	while(p_lst){
		// 子プロセスを作ってそこでパイプ処理を行う
		if(child = fork())
			wait(&status);
		else
			exec_pipe(p_lst->c_lst);
		p_lst = p_lst->next;
	}
}
```

パイプ処理する関数(1/13作成)
```
void exec_pipe(cmd_lst *lst)
{
	int pid;
	int fds[2];
	int status;

	if(!(lst->next)){
		execvp(lst->arg[0], lst->arg);
		exit(0);
	}
	pipe(fds);
	if((pid = fork())){
		// parent
		close(fds[1]);
		dup2(fds[0], 0);
		close(fds[0]);
		execvp(lst->arg[0], lst->arg);
		wait(&status);
		exit(WEXITSTATUS(status));
	}else{
		// child
		close(fds[0]);
		dup2(fds[1], 1);
		close(fds[1]);
		exec_pipe(lst->next);
		exit(0);
	}
}
```