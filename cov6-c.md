# cov6.c — simulated-annealing search for block coverings

Cycle-based simulated annealing over B blocks of 7 points on {1..17}, minimizing uncovered triples. Moves: point-replace (75%) and cross-block point swap (25%); reheating cycles; restart from best with perturbation; stuck-kicks when no improvement for 1.5M moves. Found this run's 28-block covering in ~4 minutes; plateaus at 3 uncovered for 27 blocks even after 1e9 moves (three long runs, different seeds).

```c
// usage: ./cov6 B seed timelimit_seconds out_prefix ; writes out_prefix.sol on success
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <math.h>

#define N 17
#define K 7
#define T 680
#define MAXB 40

static int tripIdx[N][N][N];
static int blocks[MAXB][K];
static int inBl[MAXB][N];
static int cnt[T];
static int bestB[MAXB][K];
static int B, unc, best;
static unsigned long long rng;
static double r01(void){ rng^=rng<<13; rng^=rng>>7; rng^=rng<<17; return (double)(rng>>11)/9007199254740992.0; }

static inline int tidx(int a,int b,int c){int s[3]={a,b,c},t;
  if(s[1]<s[0]){t=s[0];s[0]=s[1];s[1]=t;}
  if(s[2]<s[1]){t=s[1];s[1]=s[2];s[2]=t; if(s[1]<s[0]){t=s[0];s[0]=s[1];s[1]=t;}}
  return tripIdx[s[0]][s[1]][s[2]];}

static void rand_init(void){
  for(int i=0;i<B;i++){ for(int j=0;j<N;j++)inBl[i][j]=0;
    for(int j=0;j<K;j++){int p;do p=(int)(r01()*N);while(inBl[i][p]);inBl[i][p]=1;blocks[i][j]=p;} } }

static int recount(void){ memset(cnt,0,sizeof cnt);
  for(int i=0;i<B;i++)for(int a=0;a<K;a++)for(int b=a+1;b<K;b++)for(int c=b+1;c<K;c++)
    cnt[tidx(blocks[i][a],blocks[i][b],blocks[i][c])]++;
  int u=0;for(int t=0;t<T;t++)u+=(cnt[t]==0); return u; }

static int aff[160], nAff;
static void note_block_triples(int bi){ for(int a=0;a<K;a++)for(int b=a+1;b<K;b++)for(int c=b+1;c<K;c++)
    aff[nAff++]=tidx(blocks[bi][a],blocks[bi][b],blocks[bi][c]); }

int main(int argc,char**argv){
  B=atoi(argv[1]);
  rng=strtoull(argv[2],0,10)*6364136223846793005ull+1442695040888963407ull;
  long tl=atol(argv[3]); const char*out=argv[4];
  int t=0; for(int a=0;a<N;a++)for(int b=a+1;b<N;b++)for(int c=b+1;c<N;c++)tripIdx[a][b][c]=t++;
  time_t st=time(0); best=1<<30; long long total=0; int cyc=0;
  while((long)(time(0)-st)<tl && best>0){
    cyc++;
    if(cyc==1||best>T/3) rand_init();
    else { memcpy(blocks,bestB,sizeof blocks); memset(inBl,0,sizeof inBl);
      for(int i=0;i<B;i++)for(int j=0;j<K;j++)inBl[i][blocks[i][j]]=1;
      for(int m=0;m<4;m++){int bi=(int)(r01()*B),j=(int)(r01()*K),p;
        do p=(int)(r01()*N);while(inBl[bi][p]);
        inBl[bi][blocks[bi][j]]=0;inBl[bi][p]=1;blocks[bi][j]=p;} }
    unc=recount();
    const double T0=4.0,T1=0.05; const long long CI=4000000;
    long long since=0;
    for(long long it=0;it<CI&&best>0;it++){
      total++;
      if((total&0x3FFFF)==0&&(long)(time(0)-st)>=tl)break;
      double temp=T0*pow(T1/T0,(double)it/CI);
      if(r01()<0.75){
        int bi=(int)(r01()*B),oj=(int)(r01()*K),p;
        do p=(int)(r01()*N);while(inBl[bi][p]);
        int q=blocks[bi][oj]; int d=0,x[6],n=0;
        for(int j=0;j<K;j++)if(j!=oj)x[n++]=blocks[bi][j];
        for(int a=0;a<n;a++)for(int b=a+1;b<n;b++){
          int ti=tidx(q,x[a],x[b]);int c0=cnt[ti];cnt[ti]--;if(c0==1)d++;
          int tj=tidx(p,x[a],x[b]);int c1=cnt[tj];if(c1==0)d--;cnt[tj]++; }
        if(d<=0||r01()<exp(-(double)d/temp)){
          blocks[bi][oj]=p;inBl[bi][q]=0;inBl[bi][p]=1;unc+=d;
          if(unc<best){best=unc;memcpy(bestB,blocks,sizeof blocks);since=0;if(best==0)break;}
        } else for(int a=0;a<n;a++)for(int b=a+1;b<n;b++){cnt[tidx(p,x[a],x[b])]--;cnt[tidx(q,x[a],x[b])]++;}
      } else {
        int bi=(int)(r01()*B),bj=(int)(r01()*B); if(bi==bj)continue;
        int oi=(int)(r01()*K),oj2=(int)(r01()*K);
        int q=blocks[bi][oi],r=blocks[bj][oj2];
        if(inBl[bi][r]||inBl[bj][q])continue;
        nAff=0; note_block_triples(bi); note_block_triples(bj);
        int oldc[160],d=0;
        for(int u=0;u<nAff;u++){oldc[u]=cnt[aff[u]];cnt[aff[u]]--; if(oldc[u]==1)d++;}
        blocks[bi][oi]=r;blocks[bj][oj2]=q;inBl[bi][q]=0;inBl[bi][r]=1;inBl[bj][r]=0;inBl[bj][q]=1;
        nAff=0; note_block_triples(bi); note_block_triples(bj);
        for(int u=0;u<nAff;u++){int c1=cnt[aff[u]];if(c1==0)d--;cnt[aff[u]]++;}
        if(d<=0||r01()<exp(-(double)d/temp)){
          unc+=d;
          if(unc<best){best=unc;memcpy(bestB,blocks,sizeof blocks);since=0;if(best==0)break;}
        } else {
          for(int u=0;u<nAff;u++)cnt[aff[u]]--;
          blocks[bi][oi]=q;blocks[bj][oj2]=r;inBl[bi][q]=1;inBl[bi][r]=0;inBl[bj][r]=1;inBl[bj][q]=0;
          nAff=0;note_block_triples(bi);note_block_triples(bj);
          for(int u=0;u<nAff;u++)cnt[aff[u]]++;
        }
      }
      since++;
      if(since>1500000){
        for(int m=0;m<8;m++){int bi=(int)(r01()*B),oj=(int)(r01()*K),p;
          do p=(int)(r01()*N);while(inBl[bi][p]);
          int q=blocks[bi][oj];int x[6],n=0;
          for(int j=0;j<K;j++)if(j!=oj)x[n++]=blocks[bi][j];
          for(int a=0;a<n;a++)for(int b=a+1;b<n;b++){cnt[tidx(q,x[a],x[b])]--;cnt[tidx(p,x[a],x[b])]++;}
          blocks[bi][oj]=p;inBl[bi][q]=0;inBl[bi][p]=1; }
        unc=recount(); since=0;
      }
    }
  }
  printf("BEST %d cycles %d iters %lld\n",best,cyc,total);
  if(out){char fn[300];snprintf(fn,sizeof fn,"%s.best",out);
    FILE*f=fopen(fn,"w");fprintf(f,"%d\n",best);
    for(int i=0;i<B;i++){for(int j=0;j<K;j++)fprintf(f,"%d ",bestB[i][j]+1);fprintf(f,"\n");}
    fclose(f);
    if(best==0){snprintf(fn,sizeof fn,"%s.sol",out);f=fopen(fn,"w");
      for(int i=0;i<B;i++){for(int j=0;j<K;j++)fprintf(f,"%d ",bestB[i][j]+1);fprintf(f,"\n");}
      fclose(f);} }
  return 0;
}
```
