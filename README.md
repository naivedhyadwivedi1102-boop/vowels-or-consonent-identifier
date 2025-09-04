# vowels-or-consonent-identifier
#include <stdio.h>

int main() {
   char alp;
   printf("enter alphabet : ");
   scanf("%c",&alp);
   if (alp=='a'||alp=='e'||alp=='i'||alp=='o'||alp=='u'||alp=='A'||alp=='E'||alp=='I'||alp=='O'||alp=='U'){
       printf("vowels");
   }
   else{printf("consonents");}
    return 0;
}
