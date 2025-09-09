#include<stdio.h>
#include<stdlib.h>
struct node{
    int roll;
    char name[20];
    float marks;
    struct node* next;
};
int main(){
struct node*temp=NULL ,*head=NULL,*newnode= NULL;
int choice =1,count=0;
while(choice){
newnode=(struct node*)malloc(sizeof(struct node));
printf("enter the number\n");
scanf("%d %s %f",&newnode->roll,newnode->name,&newnode->marks);
newnode->next=0;
if(head==NULL){
    head=temp=newnode;
}
else{
    temp->next=newnode;
    temp=newnode;
}
printf("you want another\n");
scanf("%d",&choice);
}
temp=head;
while(temp!=NULL){
    printf("%d %s %f\n",temp->roll,temp->name,temp->marks);
    temp=temp->next;
    count++;
}
printf("values %d\n",count);
}

# linked-list
