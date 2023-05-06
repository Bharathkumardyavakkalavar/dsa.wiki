#include<stdio.h>
int main()
{  int data[25],n,i,j,temp;

    FILE*fpointer;
    FILE*fp;

    fpointer=fopen("123.txt","r");
    if(fpointer==NULL)
    {
        printf("unable to open");
    }
    else{

      fscanf(fpointer,"%d",&n);
      printf("%d",n);
      for(int i=0;i<n;i++)
      {
          fscanf(fpointer,"%d",&data[i]);
      }
      printf(" \n array read from file is :");
      for(int i=0;i<n;i++)
      {
          printf("  %d   ",data[i]);
      }

        fclose(fpointer);


       for(i=0;i<n-1;i++)
        for(j=0;j<n-1-i;j++)
       {
           if (data[j]>data[j+1])
           {
               temp=data[j];
               data[j]=data[j+1];
               data[j+1]=temp;
           }

       }
  printf("\n sorted array \n");
       for(int i=0;i<n;i++)
      {
          printf("  %d   ",data[i]);
      }

      fp=fopen("sorted.txt","w");
      if(fp==NULL)
       {
        printf("unable to open");
    }
    else{
        for(int d=0;d<n;d++)
        {
            fprintf(fp,"%d",data[d]);
        }
    }
}
}
