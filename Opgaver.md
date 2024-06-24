using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            string name = "Søren";
            int age = 16;
            double money = 1234.34;

            Console.WriteLine("Jeg hedder " + name + ", er " + age + " år gammel og har tjent " + money + " kr. på at lappe cykler");

            double kagemoney = 23.56;
            double pølsemoney = 65.34;
            double ølmoney = 34.67;
            double combinedmoney = kagemoney + pølsemoney + ølmoney;

            Console.WriteLine("Kage: " + kagemoney);
            Console.WriteLine("Pølse: " + pølsemoney);
            Console.WriteLine("Øl: " + ølmoney);
            Console.WriteLine("I alt, beregning: " + combinedmoney);

            Console.WriteLine("Skriv dit navn og din alder");
            string name2 = Console.ReadLine();
            int age2 = Int32.Parse(Console.ReadLine());
            Console.WriteLine("Dit navn er " + name2 + " og din alder er " + age2);





        }
    }
}