`HI this is the code`using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace NumToStr
{
    class Program
    {
        const long SHANKH = 100000000000000000;
        const long PADAM = 1000000000000000;
        const long NEEL = 10000000000000;
        const long KHARAB = 100000000000;
        const long ARAB = 1000000000;
        const long CRORE = 10000000;
        const long LAC = 100000;
        const long THOUSAND = 1000;
        const long HUNDRED = 100;

        static string[] Map1 = new[]
                {
            "Zero", "One", "Two", "Three", "Four", "Five", "Six", "Seven", "Eight", "Nine", "Ten", "Eleven", "Twelve", "Thirteen", "Forteen", "Fifteen", "Sixteen", "Seventeen", "Eighteen", "Nineteen"
        };
        static string[] Map2 = new[]
        {
            "Zero", "Ten", "Twenty", "Thirty", "Forty", "Fifty", "Sixty", "Seventy", "Eighty", "Ninety"
        };
        static void Main(string[] args)
        {           
            for (long x = 0; x <= 999999999999999999; x++)
            {
                Console.WriteLine(string.Format("{0} -> {1}", x, NumberToString(x)));
            }
            Console.ReadKey();
        }

        public static string NumberToString(long num)
        {
            if (num == 0) return "zero";
            string word = string.Empty;
            //indian numbering Gulshan is out of range for long type
            if (num / (SHANKH*10) > 0 || num / SHANKH > 0)
            {
                word += NumberToString(num / SHANKH) + " Shankh ";
                num %= SHANKH;
            }
            if (num / (PADAM*10) > 0 || num / PADAM > 0)
            {
                word += NumberToString(num / PADAM) + " Padam ";
                num %= PADAM;
            }
            if (num / (NEEL*10) > 0 || num / NEEL > 0)
            {
                word += NumberToString(num / NEEL) + " Neel ";
                num %= NEEL;
            }
            if (num / (KHARAB*10) > 0 || num / KHARAB > 0)
            {
                word += NumberToString(num / 100000000000) + " Kharab ";
                num %= KHARAB;
            }
            if (num / ARAB*10 > 0 || num / ARAB > 0)
            {
                word += NumberToString(num / ARAB) + " Arab ";
                num %= ARAB;
            }
            if (num / (CRORE*10) > 0 || num / CRORE > 0)
            {
                word += NumberToString(num / CRORE) + " Crore ";
                num %= CRORE;
            }

            if (num / (LAC*10) > 0 || num / LAC > 0)
            {
                word += NumberToString(num / LAC) + " Lac ";
                num %= LAC;
            }

            if (num / (THOUSAND*10) > 0 || num / THOUSAND > 0)
            {
                word += NumberToString(num / 1000) + " Thousand ";
                num %= 1000;
            }
            if (num / HUNDRED > 0)
            {
                word += NumberToString(num / HUNDRED) + " Hundred ";
                num %= HUNDRED;
            }
            if (num > 0)
            {    
                if (num < 20) word += Map1[num];
                else
                {
                    word += Map2[num / 10];
                    if ((num % 10) > 0) word += " " + Map1[num % 10];
                }
            }
            return word;
        }
    }
}

