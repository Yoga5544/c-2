# c-2
struct basing details of the student
#include <stdio.h>
struct student{
char name[40];
int roll;
float percentage;
};
int main(){
    struct student s;
    printf("Enter the student name:");
    scanf("%s",&s.name);
    printf("Enter the student roll no.:");
    scanf("%d",&s.roll);
    printf("Enter the percentage of the student:");
    scanf("%f",&s.percentage);
    printf("------THE DETAILS OF THE STUDENT IS-------");
    printf("Nmae is : %s",&s.name);
    printf("Roll no. is : %d",&s.roll);
    printf("percentage is : %s",&s.percentage);
    return 0;
}
