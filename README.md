# string
c
#include <stdio.h>
#include <string.h>

int main() {
    int x;
    char str1[30],str2[30],copystr[30];
    printf(" String1:");
    scanf("%s",&str1);
     printf(" String2:");
    scanf("%s",&str2);
    int L= strlen(str1);
    printf("length of first string=%d\n",L);
    strcpy(copystr,str1);
    printf("copied string is=%s\n",copystr);
    
     x=strcmp(str1,str2);
     if(x==0){
         printf("Strings are same\n");
         
     }
    else{
        printf("Strings are Diffferent");
    }

    return 0;
}

