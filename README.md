#include<stdio.h>
int game(int arr[3][3]){
    for(int i=0;i<3;i++) {
      if((arr[i][0] != 0) &&  (arr[i][0]==arr[i][1]) && (arr[i][1]==arr[i][2])) {
         printf("game over\n");
      return 0;
      }
    }
     for(int i=0;i<3;i++) {
      if((arr[0][i] != 0) &&  (arr[0][i]==arr[1][i]) && (arr[1][i]==arr[2][i])) {
         printf("game over\n");
      return 0;
      }
    }
    if((arr[0][0] != 0) &&  (arr[0][0]==arr[1][1]) && (arr[1][1]==arr[2][2])) {
         printf("game over\n");
      return 0;
      }
    if((arr[0][2] != 0) &&  (arr[0][2]==arr[1][1]) && (arr[1][1]==arr[2][0])) {
         printf("game over\n");
      return 0;
      }
    return 1;
    }

int main() {
    int ttt[3][3]={0};
    int i,j;
    int moves=0;
    
    printf("game begins\n");
    while(game(ttt)==1 && moves<9){
    
    printf("player 1 enter the row and column you wish to choose :\n");
    scanf("%d",&i);
    scanf("%d",&j);
    ttt[i][j]=1;
    if(game(ttt)==0) {
      printf("player 1 wins huraaayy\n");
       goto print;
       }
       moves++;
       if(moves==9){
         goto print;
         }
    
    printf("player 2 enter the row and column you wish to choose :\n");
    scanf("%d",&i);
    scanf("%d",&j);
    ttt[i][j]=2;
    if(game(ttt)==0) {
      printf("player 2 wins hurrayyyy\n");
      }
    moves++;
    
    }
    print: 
    printf("let's see the current board and printed 0 in the board means no entry made\n");
    for(i=0;i<3;i++) {
       for(j=0;j<3;j++){
           printf("%d ",ttt[i][j]);
        }
        printf("\n");
      }
    if(game(ttt)==1) {
    printf("game draws");
    }
    }
