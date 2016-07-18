#include <iostream>
bool line[505][505];
int n,m;
bool used[505];
int girl[505];
using namespace std;
bool find(int x){
    int i,j;
    for (j=1;j<=m;j++){    //扫描每个妹子
        if (line[x][j]==true && used[j]==false)
            //如果有暧昧并且还没有标记过(这里标记的意思是这次查找曾试图改变过该妹子的归属问题，但是没有成功，所以就不用瞎费工夫了）
        {
            used[j]=1;
            if (girl[j]==0 || find(girl[j])) {
                //名花无主或者能腾出个位置来，这里使用递归
                girl[j]=x;
                return true;
            }
        }
    }
    return false;
}

int main(){
    int k;
    while(EOF!=scanf("%d%d%d",&k,&n,&m)&&k){
        int all=0;
       // cin>>m>>n;
        int c,d;
        memset(line,0,sizeof(line));
        memset(girl,0,sizeof(girl));
        
        int abcdefg=0;
        for (int abcdefg = 0; abcdefg < k; ++abcdefg)
        {
            
            cin>>c;
            if (c==0) {
                break;
            }
            cin>>d;
            
            line[c][d]=1;
        }
        for (int i=1;i<=n;i++)
        {
            memset(used,0,sizeof(used));    //这个在每一步中清空
            if (find(i)) all+=1;
        }
        cout<<all<<endl;
    }
    return 0;
}