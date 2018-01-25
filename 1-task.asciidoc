#include <stdio.h>
#include <string.h>
#include <direct.h>

#define SIZE 101
 
int main()
{
   FILE * infile;
   int st = 0;
   char word [SIZE], findword[SIZE];
   
  /*infile = fopen ("C:\\Users\\Chingizime\\Desktop\\*.txt" , "r");
   scanf("%p", infile);*/
   infile = fopen ("file.txt", "r");
   printf("Input words: ");
   scanf("%s", &findword);

   if (infile == NULL) perror ("Error opening file");
   else {    
     while (!feof(infile))
     {
         if(fscanf (infile, "%s", word)!= 1)
         {
         return -1;
         }
        if(!strcmp(word, findword))
            { 
            printf("Result: ");
            printf("%s\n", word);  st++;
            }
    } 
     if(!st) puts("The word not found");
     fclose (infile);
   }
   return 0;
} 

/*Доброго времени суток!
Программа была написана для gcc компилятора MINGW32. В той же директории надо создать новый файл с расширением txt, где может быть любой текст.  Я его писала в текстовом редакторе SUBLIME.
Если я правильно поняла задание, то оно должно выглядеть приблизительно так.
С уважением Гребенникова Алла!*/