# Supermarket-Management-System
//定义与声明
#include <stdio.h>
#include <stdlib.h>
#include<string.h>
#include <windows.h> 
#define NUM 3

struct item
{
	char brand[20];
	char id[10];
	float in_price;
	float out_price;
	int storage;
};//(结构体最后要有；)

struct item_node//购物车节点结构体 
{
	struct item wanted;
	int amount;
	struct item_node* next; 
};

struct item goods[NUM];//结构体数组 
struct item_node*cart=NULL;//购物车头指针 

//修改 安全清空输入缓冲区（替代fflush(stdin)）
void clear()
 {
   while (getchar() != '\n'); //读取剩余字符直到换行
}
                                                     
//开始菜单 
int menu()
{
	int select=0;
	
	printf("请选择数字进行操作：\n");
	printf("1.建立库存信息\n");
	printf("2.显示库存信息\n");
	printf("3.购物车\n");
	printf("4.结算\n");
	printf("5.退出\n");
	printf("请选择对应数字1-5：\n");
	
	while(1)
	{
		scanf("%d",&select);
		if(select<1||select>5)
		{
		printf("输入错误，请重新输入：\n");
	
		}
		else {
			break;
		}
	}
	return select;
}
//1.建立库存信息 
void establish()
{
		FILE*fp;
		printf("请依次输入商品信息（货号和品名不可重复）\n");
	printf("-------------------\n");
	int i=0, j=0; 
	
	for(i=0; i<NUM; i++)
	{
		printf("第%d件商品：\n", i+1);
		
		while(1) {
			printf("品名：");
			scanf("%s", goods[i].brand);
		
			for(j=0; j<i; j++) {
				if(strcmp(goods[j].brand, goods[i].brand) == 0) {
					printf("品名重复了！重新输入\n");
					break; 
				}
			}
			if(j == i) break; 
		}
		
		
		while(1) {
			printf("货号：");
			scanf("%s", goods[i].id);
			
			for(j=0; j<i; j++) {
				if(strcmp(goods[j].id, goods[i].id) == 0) {
					printf("货号重复了！重新输入\n");
					break; 
				}
			}
			if(j == i) break; 
		}
		
			printf("进价："); 
			clear();
			scanf("%f",&goods[i].in_price); 
			
			printf("售价：");
			clear();
			scanf("%f",&goods[i].out_price); 
			
			printf("数量:");
			clear();
			scanf("%d",&goods[i].storage); 
			printf("\n");
		
			} 
			if((fp=fopen("goods","wb"))==NULL)
			{
				printf("创建文件失败\n");
				return ;
			}
			fwrite(goods,sizeof(struct item),NUM,fp);
			fclose(fp);
			printf("库存信息已保存！\n");
}
                                                     

//2.显示所有商品 
void dis_all()
{	
	int i=0;
	system("cls");//清屏 
	FILE*fp;
	
	// 修复：检查文件是否存在
	if((fp=fopen("goods","rb"))==NULL)
	{
		printf("文件不存在或打开失败！请先建立库存信息。\n");
		return;
	}
	// 修复：一次性读取所有商品数据
	fread(goods+i,sizeof(struct item),NUM,fp);
	fclose(fp);

		printf("==============超市库存信息==============\n");
		printf("编号\t品名\t单价\t库存数量\n ");
		printf("---------------------------------------\n");

	for(i=0;i<NUM;i++)			
		{
			
				printf("%s%8s%8.2f%9d\n",goods[i].id,goods[i].brand,goods[i].out_price,goods[i].storage);
				 
		}
		fclose(fp);
		printf("按任意键返回主菜单...");
 	    getchar(); 
}

                                                     

//购物车单3 .1
int cart_menu() 
{
	int select=0;
	
	printf("请选择操作：\n");
	printf("--------------------------------\n");
	printf("1.显示购物列表\n");
	printf("2.添加商品\n");
	printf("3.清空购物车\n");  // 新增选项
	printf("4.返回主菜单\n");  // 修改选项
	printf("--------------------------------\n");
	printf("请选择操作(1-4)：");
	
	while(1)
	{
		scanf("%d",&select);
		if(select<1||select>4)
		{
		printf("输入错误，请重新输入：\n");
	
		}
		else {
			break;
		}
	}
	return select;
	
}
                                                     
//显示购物列表 3.2
void display()
{
	struct item_node*p=cart;
	if (p==NULL)
	{
		printf("购物车为空！\n");
		return;
	}
	while(p!=NULL)
	{
		printf("--------------------------------\n");
		printf("编号\t品名\t单价\t数量\n ");
		printf("%s%8s%8.2f%8d\n",p->wanted.id,p->wanted.brand,p->wanted.out_price,p->amount);
		p=p->next;	 
	}
	
}

                                                     
//购物车添加商品3.3
void add()
{
FILE*fp;
char str[20];//获取物品名字 
int n=0;
char choice,choice2;
struct item_node*p,*p1;

	int i=0;
	system("cls");//清屏 

	
	// 修复：检查文件是否存在
	if((fp=fopen("goods","rb"))==NULL)
	{
		printf("文件不存在或打开失败！请先建立库存信息。\n");
		return;
	}
	// 修复：一次性读取所有商品数据
	fread(goods+i,sizeof(struct item),NUM,fp);
	fclose(fp);

		printf("==============超市库存信息==============\n");
		printf("编号\t品名\t单价\t库存数量\n ");
		printf("---------------------------------------\n");

	for(i=0;i<NUM;i++)			
		{
			
				printf("%s%8s%8.2f%9d\n",goods[i].id,goods[i].brand,goods[i].out_price,goods[i].storage);
				 
		}
		fclose(fp);


// 修复：先读取商品数据到内存
	if((fp=fopen("goods","rb"))==NULL)
	{
		printf("文件不存在或打开失败！请先建立库存信息。\n");
		return;
	}

	int item_read=fread(goods,sizeof(struct item),NUM,fp);
	fclose(fp);
	
	    if (item_read== 0) 
		{
        printf("商品库存为空！\n");
        return;
   		 }
	
do
{
	printf("输入所需物品名称或者编号：\n");
   		// 修复核心：先清空输入缓冲区的残留换行，再读取输入
		clear(); // 关键！读取并丢弃缓冲区的残留字符（比如换行）
		fgets(str, sizeof(str), stdin);// 替换不安全的gets
		// 去除fgets读取的换行符
		str[strcspn(str, "\n")] = '\0';

	
	int found=0;	
	int i=0;
	for(i=0;i<NUM;i++)
		{
			if((strcmp(goods[i].brand,str)==0||strcmp(goods[i].id,str)==0)&&goods[i].storage!=0)
				{
					found=1;
					printf("已找到所需的物品\n");
					printf("--------------------------------\n");
					printf("编号\t品名\t单价\t库存数量\n ");
					printf("%s%8s%8.2f%9d\n",goods[i].id,goods[i].brand,goods[i].out_price,goods[i].storage);
					printf("请输入所需要数量：\n");				
					scanf("%d",&n);
					
					if(n>goods[i].storage)
					{
						printf("库存不足\n");
						break; 
					}
			
					printf("是否购买？（Y/N)\n");
					clear();
					choice=getchar();
				
					if(choice=='Y'||choice=='y')
					{
				
					p1=(struct item_node*)malloc(sizeof(struct item_node));//malloc申请内存 
					
				
						if(p1==NULL)
						{
							printf("内存申请失败！\n");
							exit(1); 
						}
					}
					
					p1->amount=n; 
					p1->wanted=goods[i];
					p1->next=NULL;
			
				//购物车链表 
					if(cart==NULL)
					{
						cart=p1;
					}
					
					else
					{
						p=cart;
						while(p->next!=NULL)
						{
							p=p->next;
						
						}
					
						p->next = p1;
					}
				
                    
                    
                
                 break;  	
				}
	   }
			

	if(!found)
	{
		printf("未找到所需商品\n");
		
	}

	printf("是否继续购物？(Y/N):\n") ;
	clear();
	scanf("%c",&choice2);
	
 }while(choice2=='Y'||choice2=='y');
} 
                                                     
//清空购物车
void clear_cart()
{
	struct item_node*p=cart;
	struct item_node*temp;

	while(p!=NULL)
	{
		temp=p;
		p=p->next;
		free(temp);
	}	
	cart=NULL;
	printf("购物车已清空！\n");
	
}

                                                     

//3.购物车
void shop_cart()
{
	system("cls");
	while(1)
	{
		switch(cart_menu())
		{
	
		case 1:
			display();
		break;
		case 2:
		
			add();
			break;
		case 3:
			clear_cart();
			break;
		case 4:// 修复：修改为返回主菜单
		printf("退出，返回主菜单\n");
		return;
			break;
		}
	}
 } 

                                                     
//4.结算 
void  calculate()
{
	int i=0;
	float total=0,pay;
	struct item_node*p=cart;

	// 修复检查购物车是否为空
	if(cart == NULL)
	{
		printf("购物车为空，无法结算！\n");
		return;
	}
	
	// 显示购物车清单
	printf("================结算清单=================\n");
	display();

	FILE*fp;
	if((fp=fopen("goods","rb+"))==NULL)//rb+读写为后续更新数据 
	{
		printf("文件打开失败！\n");
		return;
	}
		// 修复：读取商品数据到内存 
	fread(goods, sizeof(struct item), NUM, fp);

	// 计算总价并更新库存(此为数组上更新数据） 
	p = cart; //重新指向 
	while(p!=NULL)
	{
		total+=p->wanted.out_price*p->amount;
	// 更新库存（内存中 
		int i=0;
		for(i=0; i<NUM; i++)
		{
			if(strcmp(goods[i].id, p->wanted.id) == 0)
			{
				goods[i].storage -= p->amount;
				break;
			}
		}
		p=p->next;
		
	}
	rewind(fp);
	int w;
	w=fwrite(goods,sizeof(struct item),NUM,fp);
	fclose(fp);
	
	  if(w == NUM) {
        printf("库存信息已成功更新到文件！\n");
    } else {
        printf("警告：库存信息更新不完全！\n");
    }
    
	printf("----------------------------------------\n");
	printf("总计：%7.2f\n",total);
	printf("输入支付金额：");
	scanf("%f",&pay);
	// 修复：检查支付金额是否足够
	if(pay < total)
	{
		printf("支付金额不足！\n");
		return;
	}
	
	printf("实收：%.2f元\n", pay);
	printf("找零：%.2f元\n", pay - total);
	printf("感谢您的购买！\n");
	
	// 清空购物车
	clear_cart();

}
                                                                         
int main()
{
	int running = 1;  // 修复：添加运行控制变量
	
	FILE*fp;
	
	printf("******************************\n");
	printf("*****欢迎进入超市管理系统*****\n");
	printf("******************************\n");
	
	
	while(running)//修改主循环结构(内循环改为外循环 
	{
		switch(menu())//menu后要有（） 
		{
		
		
			case 1:
			establish();
			break;
			case 2:
			dis_all();
			break;
			case 3:
			shop_cart();
			// 修复：购物车退出后，暂停+清屏前提示，确保回到主菜单
			printf("\n按任意键回到主菜单..."); 
			clear();
			getchar();
			system("cls");
			break;
			case 4:
			
			calculate();
			break;
			case 5:
		
			printf("感谢！");
			return 0; 
			break;
		}
		printf("\n");
	}
	// 修复：程序退出前释放购物车内存
	clear_cart();
	
	return 0;
}
